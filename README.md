# RSNA Knee Abnormality: retrospective

A short, honest writeup of my entry in the Kaggle RSNA Knee Abnormality
competition, which closed on 22 October 2026. The task was to predict knee
MRI findings from medical images.

## Result

| | |
|---|---|
| Submissions | 12 |
| Best public score | 0.672 |
| Best private score | 0.655 |

The private score came in 0.017 below the public best. That gap is the main
lesson of this entry: with a modest number of submissions, the public
leaderboard was a noisy guide, and the version that looked best in public was
not the strongest one in private.

## What is in this repository

This is a retrospective, not a runnable solution. The competition data is not
included and stays under the competition rules. My working notebooks from the
competition are on Kaggle under the names `rsna-knee` and `rsna-knee2`.

Pretrained image backbones I experimented with during the competition
(EfficientNetV2 and ConvNeXt weights) are documented separately on Kaggle
with their original attribution. They are third party pretrained weights, not
my own work, and they are not redistributed here.

## What I would do differently

- Trust local cross validation over small public leaderboard differences when
  picking final submissions.
- Keep an experiment log from day one, so every score can be traced back to
  the exact change that produced it.
- Reserve the last submissions for the most stable model, not the one with
  the luckiest public score.

## License

MIT for the text in this repository. See `LICENSE`.
