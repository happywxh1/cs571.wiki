**1. Feature Engineering**  
The default parser is used in the feature engineering, DEPParser. The main tested feature is in the new feature file MyDEPFeatureTemplate
Just set variable feature_template=1 in DEPTrain to use the revised feature.

**2. Machine learning algorithm**   
Mainly adagrad and mini-batch learning algorithm are tested. Just link different configuration file to use different algorithms, "config_train_dep.xml" for adagrad and "config_train_dep2.xml" for mini-batch.

**3. Beam search**  
We try to use beam search to further improve the accuracy. However, we can not make it work. The code of failed parser, which extend NLPComponent, is given in the report.

**4. Speed Test**   
Something is not correct with the code for SpeedTest. Two different models for Mold and Stanford are saved and can be found in the dropbbox link: https://www.dropbox.com/s/5h7jpvz64n27ti3/mold?dl=0  https://www.dropbox.com/s/o62omrxgo328gay/Stanford?dl=0