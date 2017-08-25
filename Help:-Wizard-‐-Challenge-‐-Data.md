In this version of Chalab, datasets must be formatted in the AutoML format:

<p><em><strong>The datasets cover a wide range of application areas: pharmacology, medicine, marketing, ecology, text, image, video and speech processing. The number of variables and samples vary between thousands and millions. The datasets span a range difficulties (sparsity, missing data, noise, categorical variables, etc.). All datasets will be pre-formatted in a fixed-length feature-based representation. </strong></em></p>
<p>All datasets are preprocessed in the same way and include the following text files:</p>
<ul>
<li>[basename]_train.data</li>
<li>[basename]_train.solution</li>
<li>[basename]_valid.data</li>
<li>[basename]_test.data</li>
<li>[basename]_public.info</li>
</ul>
<p>where [basename] is the dataset name. We use several formats:</p>
<ul>
<li><strong>Data files</strong>:
<ul>
<li>Full matrices are represented as space delimited numeric value tables, samples in lines and features in columns.</li>
<li>Sparse binary matrices are represented lists of indices of non zero feature values. Each line contains the list representing one sample.</li>
<li>Sparse numeric matrices include lists of pairs "index:value". Each line contains the list representing one sample.</li>
</ul>
</li>
<li><strong>Solution files</strong>: Target values (one value or vector per line, corresponding to the target values of one sample). The solution files of the validation and test data are omitted. The goal of the challenge is to produce prediction values for these solution files.</li>
</ul>
<p>The info file contains the following fields: <small></small></p>
<ul>
<li>usage = 'AutoML challenge 2014'.</li>
<li>name = dataset name.</li>
<li><strong>task</strong> = 'regression', 'binary.classification', 'multiclass.classification', or 'multilabel.classification'.</li>
<li>target_type = 'Numerical' or 'Binary' (we do not use categorical targets; multiclass problems for c classes have c binary targets).</li>
<li>feat_type = 'Numerical', 'Categorical', or 'Binary'.</li>
<li><strong>metric</strong> = 'r2_metric', 'auc_metric', 'bac_metric', 'f1_metric', or 'pac_metric'.</li>
<li>feat_num = number or variables (or features), i.e. number of columns of the data matrix.</li>
<li>target_num = number of target values (1 for regression and same as label_num for classification problems, because we do not use categorical targets)</li>
<li>label_num = number of labels for classification problems (same as target_num or NA for regression).</li>
<li>train_num = number of training examples.</li>
<li>valid_num = number of validation set examples.</li>
<li>test_num = number of test set examples.</li>
<li>has_categorical = existence of categorical variable (yes=1, no=0).</li>
<li>has_missing = existence of missing values (yes=1, no=0).</li>
<li>is_sparse = the data matrix is a sparse matrix (yes=1, no=0).</li>
<li><strong>time_budget</strong> = the time budget in seconds.</li>
</ul>
<p><small></small> Three fields are of particular importance: <strong>task</strong>, <strong>metric</strong>, and <strong>time_budget</strong>. They vary from dataset to dataset. If code is submitted, training and testing must be done within the time budget, including data reading and result writing to file. The results will be evaluated with the given metric for the given task. Some metrics are computed differently for multilabel and multiclass classification. WARNING: Editing the "info" file with an editor may introduce special characters that will render it unreadable by our sample code. In round 0, we used data from previous challenges to carve out tasks illustrating various difficulties you might encounter in this new challenge:</p>
<ul>