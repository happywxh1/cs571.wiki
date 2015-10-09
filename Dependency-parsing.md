1. Feature Engineering
The default parser is used in the feature engineering, DEPParser. The main tested feature is in the new feature file MyDEPFeatureTemplate
Just set variable feature_template=1 in DEPTrain to use the revised feature.

2. Machine learning algorithm
Mainly adagrad and mini-batch learning algorithm are tested. Just link different configuration file to use different algorithms, "config_train_dep.xml" for adagrad and "config_train_dep2.xml" for mini-batch.

3. Beam search
We try to use beam search to further improve the accuracy. However, we can not make it work. The code of failed parser, which extend NLPComponent, is given in the report.

4. Speed Test
Two different models for Mold and Stanford can be found in the git-repo. The