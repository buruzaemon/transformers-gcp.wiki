## Create a Python 3.8 environment with `conda`

1. Create a new `conda` environment based on Python 3.8; install some other goodies, too:

    <pre>conda create -n transformers-py38 python=3.8         ¥
                                     setuptools         ¥
                                     wheel              ¥
                                     ipywidgets         ¥
                                     ipykernel          ¥
                                     jupyterlab         ¥
                                     jupyterlab_widgets ¥
                                     matplotlib         ¥
                                     numpy              ¥
                                     scipy              ¥
                                     scikit-learn       ¥
                                     pandas             ¥
                                     ipympl             ¥
                                     jinja2=3.0.3       ¥
                                     nbconvert=6.4.4</pre>

2. Activate your newly-created `conda` environment:

    `conda activate transformers-py38`

3. Next, install the prerequisite libraries for `pyannote.audio`:

    `conda install pytorch=1.11.0 torchvision=0.12.0 torchaudio=0.11.0 -c pytorch`


