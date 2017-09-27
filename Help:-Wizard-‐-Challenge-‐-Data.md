Use "Pick another dataset" if you want to change dataset.

# AutoML format

In this version of Chalab, datasets must be formatted in the AutoML format. [DOWNLOAD AN EXAMPLE](https://github.com/codalab/chalab/blob/master/chalab/static/chalab/resource/iris.zip).

<p><em><strong>Organizers are encouraged to propose tasks of **CLASSIFICATION** (binary, multi-label, or multi-class) or **REGRESSION** (predictions of a continuous variable). The datasets can cover a wide range of application areas, such as pharmacology, medicine, marketing, ecology, text, image, video and speech processing and span a range difficulties (sparsity, missing data, noise, categorical variables, etc.). BUT, all datasets must be pre-formatted in a <b>fixed-length feature-based representation</b>. The number of variables and samples can vary between thousands and millions. BUT, the size of the zipped achieve containing ALL the data, must <b>not exceed 200 MB</b>.</strong></em></p>
<p>The data files should be <b>put under a directory of name DataName/</b>, where DataName is the dataset name, and zipped. They should include the following text files [GROUPED VERSION]:
<ul>
    <li>DataName.data
    <li>DataName.solution
</ul>
<p>OR [SPLIT VERSION]:
<ul>
<li>DataName_train.data</li>
<li>DataName_train.solution</li>
<li>DataName_valid.data</li>
<li>DataName_valid.solution</li>
<li>DataName_test.data</li>
<li>DataName_test.solution</li>
</ul>
If the data are supplied without a split into train, valid(ation) and test sets, Chalab will perform the split. However, it is sometimes better that the organizers perform the split themselves. For example, the organizers may want NOT to mix data from different sources in the training and {validation and test} sets. In a speaker independent speech recognition task, for instance, one should have different speakers for training and testing. Chalab would not take that into account and would perform a random split mixing data from all speakers in all sets.
<p> We use several data formats:</p>

<ul>
<li><strong>Data files</strong>:
<ul>
<li>Full matrices are represented as space delimited numeric value tables, samples in lines and features in columns.</li>
<li>Sparse binary matrices are represented lists of indices of non zero feature values. Each line contains the list representing one sample.</li>
<li>Sparse numeric matrices include lists of pairs "index:value". Each line contains the list representing one sample.</li>
</ul>
<li><strong>Solution files</strong>: Target values (one value or vector per line, corresponding to the target values of one sample). The solution files of the validation and test data are hidden to the participants. The goal of the challenge is to produce prediction values for these solution files.</li>
</ul>

# Optional header files and type files

<p> Unrecognized file names will be ignored by Chalab. However, several other optional files may be provided, including column headings:
<ul>
<li>DataName_feat.name </li>
<li>DataName_label.name </li>
</ul>
The files DataName.feat_name and DataName.label_name provide the column headers of data files (features) and solution files (labels) respectively. They are text files with one entry per line (for each column header). These two files will be made available to participants. They can be useful for data visualisation purposes. 
<p>
Also optionally, you may supply the feature types (Numerical, Binary, or Categorical) is file:
<ul>
<li>DataName_feat.type </li>
</ul>
The number of lines in this text file is the same as the number of features.

# Optional public documentation
<p> We also encourage the organizers to supply optional public documentation files with all datasets:
<ul>
<li>DataName_public.info (will be made available to participants).</li>
</ul>
<p>The DataName_public.info file contains the following fields (you may supply only a subset of such fields): </p>
<ul>
<li>usage = 'Challenge name'.</li>
<li>name = 'DataName' (dataset short nickname to be used in file names).</li>
<li><strong>task</strong> = 'regression', 'binary.classification', 'multiclass.classification', or 'multilabel.classification'.</li>
<li>target_type = 'Numerical' or 'Binary' (we do not use categorical targets; multiclass problems for c classes have c binary targets).</li>
<li>feat_type = 'Numerical', 'Categorical', or 'Binary'.</li>
<li><strong>metric</strong> = An AutoML metric such as'r2_metric', 'auc_metric', 'bac_metric', 'f1_metric', 'pac_metric', or your own metric.</li>
<li>feat_num = number or variables (or features), i.e. number of columns of the data matrix.</li>
<li>target_num = number of target values (1 for regression and same as label_num for classification problems, because we do not use categorical targets)</li>
<li>label_num = number of labels for classification problems (same as target_num or NA for regression).</li>
<li>train_num = number of training examples.</li>
<li>valid_num = number of validation set examples.</li>
<li>test_num = number of test set examples.</li>
<li>has_categorical = existence of categorical variable (yes=1, no=0).</li>
<li>has_missing = existence of missing values (yes=1, no=0).</li>
<li>is_sparse = the data matrix is a sparse matrix (yes=1, no=0).</li>
<li><strong>time_budget</strong> = the time budget in seconds. In this version of Chalab, we impose a maximum of 500 seconds of execution time per submission.</li>
</ul>
<p><small></small> Three fields are of particular importance: <strong>task</strong>, <strong>metric</strong>, and <strong>time_budget</strong>. They vary from dataset to dataset. If code is submitted, training and testing must be done within the time budget, including data reading and result writing to file. The results will be evaluated with the given metric for the given task. Some metrics are computed differently for multilabel and multiclass classification. WARNING: Editing the "info" file with an editor may introduce special characters that will render it unreadable by our sample code.</p>

# Optional private documentation
You may also include:
<ul>
<li>DataName_private.info (will be kept confidential)</li>
</ul>
This file will be NOT be downloadable by participants, it will be kept as documentation for you, for further reference.

<p>The DataName_private.info file contains the following fields: </p>

<ul>
<li>title = 'Original data title/name.'
<li>keywords = Any relevant keyword, for example: 'text.classification,document.processing'
<li>authors = 'List of original data providers.'
<li>resource_url = 'URL of where the data came from'
<li>contact_name = 'Name of the person who formatted the data'
<li>contact_url = 'URL of the contact person (to avoid listing the email)'
<li>license = 'URL of a license, e.g. nay open data license such as http://creativecommons.org/about/cc0'
<li>date_created = 'Date of data release'
<li>past_usage = 'Whether the data were used in other challenges or benchmarks or in published papers.'
<li>description = 'Detailed data description.'
<li>preparation = 'How the data were prepared, preprocessed. Methods for anonymizing, subsampling, etc.'
<li>representation = 'What the features represent (e.g. word frequencies in a document, pixels, etc.'
<li>real_feat_num = An integer number indicating the number of "true" (informative) features.
<li>probe_num = An integer number indicating the number of "fake" distractor features (probes).
<li>frac_probes = Fraction of probes (i.e. probe_num/(probe_num+real_feat_num)
<li>feat_type = { 'Numerical' 'Categorical' 'Binary' } # do not change that
<li>feat_type_freq = [     1     0     0 ] # These 3 numbers add up to one, they indicate the fraction of different types of features 'Numerical'/'Categorical'/'Binary'
<li>label_names = { 'label1' 'label2' etc. 'labeln' } # Column header of the solution files indicating the names of the labels in multi-label or multi-class tasks.
<li>train_label_freq = [ 0.00971176 0.00415485 etc. 0.0715763 ] # Frequency of the labels in training data
<li>train_label_entropy = 0.781311 # Entropy of the labels in training data
<li>train_sparsity = 0.998401 # Sparsity of training data (a number between 0 and 1 indicating the fraction of features having 0 value).
<li>train_frac_missing =     0 # The fraction of missing values in training data.
<li>valid_label_freq = [ 0.0094996 0.00395019 etc. 0.0710078 ]  # Frequency of the labels in validation data
<li>valid_label_entropy = 0.780359 # Entropy of the labels in validation data
<li>valid_sparsity = 0.998397 # Sparsity of validation data
<li>valid_frac_missing =     0 # The fraction of missing values in validation data.
<li>test_label_freq = [ 0.00999453 0.00395133 etc. 0.0719716 ] # Frequency of the labels in test data
<li>test_label_entropy = 0.781757 # Entropy of the labels in test data
<li>test_sparsity = 0.998401 # Sparsity of test data
<li>test_frac_missing =     0 # The fraction of missing values in test data.
<li>train_data_aspect_ratio = 3.81305 # Ratio of number of features over the number of training examples.
</ul>