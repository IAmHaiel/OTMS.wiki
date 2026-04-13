# Customized GitFlow Approach
The team will be using a customized approach of GitFlow as their branching strategy to organize the features and development of the application to minimize the risk of failures, while also maintaining a clean history for auditing and rollbacks.

| Branch | Purpose |
| -------- | -------- |
| Main | This will be used for already developed and tested features, it means it is ready for submission. |
| Release | This branch will be used when a feature is ready for testing, and when it is all settled it will be pushed to Main. |
| Development | This branch will be used when a feature is done, after the developers tested the feature and no problems arise from their side, it will be handed to Release. |
| Development/Feature | This branch will be used for developing the features. |
| Release/Hotfix | This branch will be used for fixing bugs quickly and returning it back to Release after fixing. |
| Main/Hotfix | This branch will be used if there is a bug stopped in Main, and it can be fixed quickly, a Hotfix branched from Main is suitable. |
