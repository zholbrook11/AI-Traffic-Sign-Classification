### Findings from this run

**Clean test accuracy:** CNN (no aug.) 99.04%, CNN 99.01%, ResNet-18 97.49%, SVM 88.30%

**Model selected on validation data:** CNN

**SVM**
- Mean accuracy under corruption: 53.44% (keeps 60.5% of its clean accuracy)
- Most damaging condition: rotation (average accuracy 37.88%)
- Lowest-F1 classes: Ice / snow (0.53), Speed limit 20 (0.65), Traffic signals (0.68)
- CPU latency: 3.7 ms per frame

**CNN**
- Mean accuracy under corruption: 79.99% (keeps 80.9% of its clean accuracy)
- Most damaging condition: partial occlusion (average accuracy 44.47%)
- Lowest-F1 classes: End of all limits (0.93), Ice / snow (0.95), Speed limit 60 (0.96)
- CPU latency: 4.3 ms per frame

**CNN (no aug.)**
- Mean accuracy under corruption: 77.88% (keeps 78.7% of its clean accuracy)
- Most damaging condition: partial occlusion (average accuracy 45.08%)
- Lowest-F1 classes: Dangerous curve right (0.94), Ice / snow (0.96), End of speed limit 80 (0.96)
- CPU latency: 4.4 ms per frame

**ResNet-18**
- Mean accuracy under corruption: 73.90% (keeps 75.8% of its clean accuracy)
- Most damaging condition: partial occlusion (average accuracy 39.67%)
- Lowest-F1 classes: Bumpy road (0.87), Dangerous curve right (0.89), Dangerous curve left (0.89)
- CPU latency: 32.1 ms per frame

**Effect of augmentation:** +2.1 points of mean corrupted accuracy for the CNN.

**Temporal fusion, clean:** 98.42% per frame vs 98.88% per track.

**Temporal fusion, night drive:** 81.10% per frame vs 91.62% per track.