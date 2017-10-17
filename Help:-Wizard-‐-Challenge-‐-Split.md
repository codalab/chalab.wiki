In this step, Chalab will split the data in training, valid(ation), and test set - for details on the format see [AutoML format](https://github.com/codalab/chalab/wiki/Help:-Wizard-%E2%80%90-Challenge-%E2%80%90-Data). The training set will be supplied to the participants WITH training labels (also called "solution"). This will allow them to call a method "fit" of their predictor (classifier or regressor) to create a "trained" predictive model. The valid(ation) and test sets will be supplied to the participants WITHOUT training labels. They will use the method "predict" of their predictor to generate predictions, to be scored by comparing them with the "truth values" of the labels (withheld solutions). The valid(ation) and test set are two test datasets. One is used during the "development phase" for practice purposes. The other is used during the "final phase" for final testing.

<p>If in the previous step data were supplied in the [SPLIT VERSION]:
<ul>
<li>DataName_train.data</li>
<li>DataName_train.solution</li>
<li>DataName_valid.data</li>
<li>DataName_valid.solution</li>
<li>DataName_test.data</li>
<li>DataName_test.solution</li>
</ul>
you do not have anything to do in this step.


<p> If in the previous step data were supplied in the [GROUPED VERSION]:
<ul>
    <li>DataName.data
    <li>DataName.solution
</ul>
you must supply the fraction of data you want to use in each subset of the data: training, valid(ation), and test set.