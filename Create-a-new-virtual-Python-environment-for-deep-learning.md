## Create a Python 3.8 environment with `conda` and `pip`

1. Create a new `conda` environment based on Python 3.8. We will also install some other goodies so that we can run JupyterLab without seeing errors for [`Error displaying widget: model not found`](https://discourse.jupyter.org/t/error-displaying-widget-model-not-found-how-to-fix-this/11886):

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

    Check that the `pytorch` version installed is CUDA-enabled (you should see a build string like `py3.8_cuda11.5_cudnn8.3.2_0`).

    If this is not the case, this may be because the NVIDIA driver was not installed correctly and thus the CPU version of `pytorch` gets installed. Check your NVIDIA driver installation, and re-install if needed.

4. Use `pip` next to install [`pyannote.audio`](https://github.com/pyannote/pyannote-audio). We'll also install the goodies for Transformers on [Hugging Face 🤗 ](https://huggingface.co/).

    `pip install pyannote.audio transformers datasets evaluate accelerate`

5. Lastly, we will install OpenAI's [`whisper`](https://github.com/openai/whisper) library.

    `pip install git+https://github.com/openai/whisper.git`


### `whisper` and `ffmpeg`

`whisper` depends upon the Python library `ffmpeg-python', which in turn relies on the cli `ffmpeg`. 

When using `whisper`, you may see ugly errors like:

> `RuntimeError: Failed to load audio: ffmpeg: error while loading shared libraries: libopenh264.so.5: cannot open shared object file: No such file or directory`

To solve this, you need to create a soft link to the actual `/opt/conda/envs/transformers-py38/lib/libopenh264.so.2.1.1`.