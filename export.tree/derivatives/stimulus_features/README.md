# Stimulus features

Each story has a 100-Hz speech envelope, 50-Hz Mel spectrogram, nominal 50-Hz Chinese wav2vec2 hidden state 9, 50-Hz frame-level BERT, and 12-layer word-level BERT. These features are shared across participants. Paths in `feature_manifest.tsv` are relative to the dataset root. `stimulus_derivatives.json` records model and preprocessing details.

The envelope and wav2vec2 arrays were regenerated from the released MP3 audio. The BERT word arrays use the released lexical sequence; frame-level BERT takes layer 12 from the matching word array and places it on a 20-ms grid using the first and last constituent Pinyin syllable boundaries. The legacy lexical TSV supplies words, not acoustic times. Frames outside retained words are zero, including excluded numeric-year spans. Story timing begins at audio onset.

Mel arrays and their per-story release operations are unchanged from ds008834 1.0.3. No word2vec arrays are supplied. The optional 100-Hz wav2vec2 and BERT inputs for segment retrieval are analysis products: each story is linearly interpolated separately, keeping each native frame on even indices, averaging adjacent frames on intervening indices and repeating the last frame at the final 10-ms sample. These 100-Hz arrays are not distributed here.
