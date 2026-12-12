# improving-stt-with-context

This is the final project code for Intro to Computational Linguistics.

# Installation

To set up the proper virtual environment, use the command:
```
conda env create -f environment.yaml
```

# Description

The purpose of this project is to improve the accuracy of Speech to Text model transcription by providing additional context. This project tests and compares contextual and non-contextual cases. In the base code, a contextual case includes the full audio file while the non-contextual case only uses the second half of the audio file. The accuracy is then based on the final WER for each.

This is implemented through use of OpenAI's Whisper-small model and OpenSLR's librispeech_asr dataset provided via Hugging Face. Once the model and dataset are loaded, the code tests the contextual case and then the non-contextual case, before outputting the final WER percentages for each.

# Running

To run the code, set up the virtual environment as discussed in Installation. In its base form, the code will test two cases, full contextual audio files and half non-contextual audio files. To test additional cases, the code should be modified as seen fit.

# Citation

```
@misc{hart2026,
  author = {Taylor Hart},
  year = {2026},
  title = {Improving STT With Context}
}
```
