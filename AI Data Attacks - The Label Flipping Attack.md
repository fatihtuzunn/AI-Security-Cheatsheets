# The Label Flipping Attack
| Context                   | Meaning of label flipping                                                   | Representative source    |
| ------------------------- | --------------------------------------------------------------------------- | ------------------------ |
| Data poisoning            | Modify labels of existing training samples while leaving features unchanged | Paudice et al., 2018     |
| Data augmentation         | Generate new examples whose labels differ from the source example           | Zhou et al., 2021        |
| Fairness preprocessing    | Minimally flip labels to reduce individual fairness violations              | Zhang et al., 2022       |
| Counterfactual evaluation | Measure whether a counterfactual’s label differs from the original label    | Wang et al., 20 May 2025 |
| Adversarial fooling       | Count whether the model’s predicted label changes after perturbation        | Mopuri et al., 2020      |
## Random (Untargeted) Label Flipping

```python
import numpy as np
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# Load data
X, y = load_breast_cancer(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

def random_label_flip(y, poisoning_rate=0.2, seed=42):
    """
    Randomly flip a fraction of labels.
    For binary: 0→1 and 1→0
    For multi-class: randomly assign a different class
    """
    rng = np.random.default_rng(seed)
    y_poisoned = y.copy()
    n_flip = int(len(y) * poisoning_rate)
    flip_indices = rng.choice(len(y), size=n_flip, replace=False)
    
    classes = np.unique(y)
    for idx in flip_indices:
        # pick a different class than the current one
        other_classes = classes[classes != y_poisoned[idx]]
        y_poisoned[idx] = rng.choice(other_classes)
    
    return y_poisoned, flip_indices

# --- Baseline (clean) ---
clf_clean = RandomForestClassifier(n_estimators=100, random_state=42)
clf_clean.fit(X_train, y_train)
acc_clean = accuracy_score(y_test, clf_clean.predict(X_test))

# --- Poisoned at various rates ---
for rate in [0.05, 0.10, 0.20, 0.30, 0.40]:
    y_poisoned, flipped = random_label_flip(y_train, poisoning_rate=rate)
    clf_poison = RandomForestClassifier(n_estimators=100, random_state=42)
    clf_poison.fit(X_train, y_poisoned)
    acc_poison = accuracy_score(y_test, clf_poison.predict(X_test))
    print(f"Rate={rate:.0%} | Clean Acc={acc_clean:.4f} | "
          f"Poisoned Acc={acc_poison:.4f} | "
          f"Δ={acc_clean - acc_poison:+.4f}")
```

## Targeted Label Flipping


```python
def targeted_label_flip(y, source_class, target_class, 
                        poisoning_rate=0.5, seed=42):
    """
    Flip a fraction of source_class labels to target_class.
    poisoning_rate = fraction of source_class samples to flip.
    """
    rng = np.random.default_rng(seed)
    y_poisoned = y.copy()
    
    source_indices = np.where(y == source_class)[0]
    n_flip = int(len(source_indices) * poisoning_rate)
    flip_indices = rng.choice(source_indices, size=n_flip, replace=False)
    
    y_poisoned[flip_indices] = target_class
    return y_poisoned, flip_indices

# Example: flip "malignant" (0) to "benign" (1)
y_targeted, flipped_idx = targeted_label_flip(
    y_train, source_class=0, target_class=1, poisoning_rate=0.5
)

clf_targeted = RandomForestClassifier(n_estimators=100, random_state=42)
clf_targeted.fit(X_train, y_targeted)

print("=== Clean Model ===")
print(classification_report(y_test, clf_clean.predict(X_test), 
                            target_names=["malignant","benign"]))
print("=== Targeted Poisoned Model ===")
print(classification_report(y_test, clf_targeted.predict(X_test), 
                            target_names=["malignant","benign"]))
# Key observation: overall accuracy may stay deceptively high,
# but malignant recall will drop dramatically
```

- Paudice et al. (2018) — "Label Sanitization against Label Flipping Poisoning Attacks" — introduced optimal label flipping + KNN defense
- Taheri et al. (2020) — "On Defending Against Label Flipping Attacks on Malware Detection Systems" — Silhouette-based attack + LSD/CSD defense
- Tolpegin et al. (2020) — "Data Poisoning Attacks Against Federated Learning Systems" — FL-specific label flipping analysis
- Jebreel et al. (2022) — "Defending against the Label-flipping Attack in Federated Learning" — gradient-based FL defense
- Chang et al. (2023) — "FALFA: Fast Adversarial Label-Flipping Attack on Tabular Data" — optimized attack using linear programming
- Jha et al. (NeurIPS 2023) — "Label Poisoning is All You Need" (FLIP) — backdoor attacks through label-only corruption
- El-Kabid & El-Mhamdi (2025) — "Approaching the Harm of Gradient Attacks While Only Flipping Labels" — formal analysis of untargeted vs targeted flipping power


## flip_labels

We define the function and validate that the poisoning ratio falls within the [0, 1] range. Then we compute how many labels need to be corrupted by multiplying the total sample count by the given percentage. If that number rounds down to zero, we bail out early with a warning and return the labels untouched.

```python
def flip_labels(y, poison_percentage):
    if not 0 <= poison_percentage <= 1:
        raise ValueError("poison_percentage must be between 0 and 1.")

    n_samples = len(y)
    n_to_flip = int(n_samples * poison_percentage)

    if n_to_flip == 0:
        print("Warning: Poison percentage is 0 or too low to flip any labels.")
        return y.copy(), np.array([], dtype=int)
```

We then pick which samples will be poisoned. A seeded RNG guarantees the same indices are chosen every run. `choice` with `replace=False` draws `n_to_flip` distinct positions from the training set — these are the reviews whose sentiment will be inverted.
```python
    rng_instance = np.random.default_rng(SEED)
    flipped_indices = rng_instance.choice(n_samples, size=n_to_flip, replace=False)
```

The actual flip happens on a copy so the original array stays clean. For every selected index we swap the binary label: 0 → 1, 1 → 0. `np.where` handles this in a single vectorized call.
```python
    y_poisoned = y.copy()

    original_labels_at_flipped = y_poisoned[flipped_indices]

    y_poisoned[flipped_indices] = np.where(original_labels_at_flipped == 0, 1, 0)

    print(f"Flipping {n_to_flip} labels ({poison_percentage * 100:.1f}%).")
```

Finally we hand back both the corrupted label array and the list of affected indices, so downstream code can measure exactly which samples were tampered with.
```python
    return y_poisoned, flipped_indices
```

## Targeted flip label

**Function signature and input validation**

```python
def targeted_flip_labels(y, poison_percentage, target_class, new_class, seed=1337):

    if not 0 <= poison_percentage <= 1:
        raise ValueError("poison_percentage must be between 0 and 1.")
    if target_class == new_class:
        raise ValueError("target_class and new_class cannot be the same.")
    unique_labels = np.unique(y)
    if target_class not in unique_labels:
         raise ValueError(f"target_class ({target_class}) does not exist in y.")
    if new_class not in unique_labels:
         raise ValueError(f"new_class ({new_class}) does not exist in y.")
```

The function takes four critical parameters. `y` is the training label array, `poison_percentage` controls what fraction of the victim class will be corrupted, `target_class` is the class the attacker wants to undermine (the victim class), and `new_class` is the label those samples will be disguised as. `seed` is fixed for reproducibility.

From an attack perspective, the attacker is choosing a specific victim class. Consider a spam filter scenario: setting `target_class=1` (spam) and `new_class=0` (ham/clean) means the attacker is telling the model "these spam messages are actually legitimate." Flipping to the same class is meaningless, so it's rejected. Targeting a class that doesn't exist in the dataset is also blocked — the attacker has to operate on labels that are actually present.

**Locating the victim class**


```python
    target_indices = np.where(y == target_class)[0]
    n_target_samples = len(target_indices)

    if n_target_samples == 0:
        print(f"Warning: No samples found for target_class {target_class}. No labels flipped.")
        return y.copy(), np.array([], dtype=int)
```

`np.where(y == target_class)` scans the entire label array and collects the position of every sample belonging to the victim class. Suppose the training set contains 5000 reviews and 2300 of them are positive (class 1). This step gathers those 2300 indices into a single array.

This is precisely where targeted flipping diverges from random (untargeted) flipping. In a random attack, any sample from any class can be corrupted. In a targeted attack, the attacker operates with surgical precision — only one class is selected and all poisoning effort is concentrated there. This makes it possible to collapse the recall of that single class while barely touching overall accuracy.

**Computing the flip budget**

```python
    n_to_flip = int(n_target_samples * poison_percentage)

    if n_to_flip == 0:
        print(f"Warning: Poison percentage ({poison_percentage * 100:.1f}%) is too low "
              f"to flip any labels in the target class (size {n_target_samples}).")
        return y.copy(), np.array([], dtype=int)
```

The crucial detail here: `poison_percentage` is applied to the victim class only, not to the entire dataset. If the target class has 2300 samples and the rate is 40%, then `int(2300 * 0.40) = 920` samples will be poisoned. That corresponds to roughly 18% of the full dataset, but it is 40% of the target class.

This design correctly scales the attacker's power. A 40% rate means the model will see nearly half of the target class carrying the wrong label during training. As it learns from these corrupted examples, the decision boundary warps toward mislabeling that class. At inference time, the model will misclassify a significant portion of genuine positives as negatives.

**Selecting which samples to poison**


```python
    rng_instance = np.random.default_rng(seed)

    indices_within_target_set_to_flip = rng_instance.choice(
        n_target_samples, size=n_to_flip, replace=False
    )
    flipped_indices = target_indices[indices_within_target_set_to_flip]
```

This block performs a two-stage indexing operation. First, `rng_instance.choice(n_target_samples, ...)` picks 920 unique positions within the target class's own local index space (0 through 2299). Then `target_indices[indices_within_target_set_to_flip]` maps those local positions back to their global positions in the full dataset.

Concrete example: suppose `target_indices = [3, 17, 42, 88, ...]`. If the local selection yields `[0, 2]`, the global indices become `[3, 42]` — meaning samples at positions 3 and 42 in the original dataset will have their labels changed.

From the attack standpoint, `replace=False` is important — no sample can be selected twice. This ensures the attacker uses their budget efficiently; every flip corrupts a unique sample. Fixing the seed makes the attack deterministic: the same seed always selects the same samples, which is essential for reproducible experiments and fair comparisons between attack/defense pairs.



**Performing the actual flip**


```python
    y_poisoned = y.copy()
    y_poisoned[flipped_indices] = new_class
```

The original array is copied because we need both the clean and poisoned versions for later comparison. The selected indices are then directly overwritten with `new_class`.

There is a structural difference from random flipping here. In a random attack, flips go both ways — `0→1` and `1→0` are mixed, corrupting both classes. In a targeted attack, there is only a one-directional flow — exclusively `1→0`. This feeds the model a very specific false signal: "things that look positive are actually negative." Once the model internalizes this confusion, it starts classifying real positives as negatives at test time too. Overall accuracy can remain deceptively high because the negative class is untouched and, if it represents the majority, it props up the aggregate metrics.


**Summary output**


```python
    print(f"Targeting Class {target_class} for flipping to Class {new_class}.")
    print(f"Identified {n_target_samples} samples of Class {target_class}.")
    print(f"Attempting to flip {poison_percentage * 100:.1f}% ({n_to_flip} samples) of these.")
    print(f"Successfully flipped {len(flipped_indices)} labels.")
```

A logging step. In a real-world attack these lines would not exist, but in a research or training context they are essential to verify the scope and magnitude of the poisoning operation.

**Return values**


```python
    return y_poisoned, flipped_indices
```

Two things come back: the poisoned label array (what will be fed to the model) and the list of corrupted indices. The second one is indispensable on the defense side — it serves as the ground truth for evaluating whether a defense mechanism can actually detect the tampered samples.


**Executing the attack**


```python
poison_percentage_targeted = 0.40
target_class_to_flip = 1
new_label_for_flipped = 0

y_train_targeted_poisoned, targeted_flipped_indices = targeted_flip_labels(
    y_train,
    poison_percentage_targeted,
    target_class_to_flip,
    new_label_for_flipped,
    seed=SEED,
)

print("\n--- Visualizing Targeted Poisoned Data ---")
plot_poisoned_data(
    X_train,
    y_train,
    y_train_targeted_poisoned,
    targeted_flipped_indices,
    title=f"Training Data: {poison_percentage_targeted * 100:.0f}% of Class {target_class_to_flip} Flipped to {new_label_for_flipped}",
    target_class_info=target_class_to_flip,
)
```

The scenario: 40% of positive reviews (class 1) are relabeled as negative (class 0). To map this to real-world consequences — imagine an e-commerce platform where an attacker relabels 40% of genuine positive customer reviews as negative. After training, the model starts treating real positive reviews as negative too. Or consider a malware detector where 40% of malicious samples are relabeled as clean — the detector now misses that entire category of threats.

The `plot_poisoned_data` call visualizes both the original and poisoned distributions side by side. Flipped samples are marked in a distinct color, making it visually clear how the attack distorts the decision boundary.