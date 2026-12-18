# ChemDraft MolScribe weights

A 16-bit (float16) copy of the MolScribe model weights, used by ChemDraft's
structure-recognition engine. It is a smaller download than the original
float32 checkpoint (194 MB instead of 1,135 MB) and gives the same answers in
our tests.

## File

| | |
|---|---|
| File | `swin_base_char_aux_1m.fp16.pth` (release `fp16-v1`) |
| Size | 194,273,060 bytes |
| SHA-256 | `62fc3d9282b10904c2ed60f67aed599ef967d490a39e1ac72595be299dfdcfb1` |

## Source

Converted from `swin_base_char_aux_1m.pth` in
[yujieq/MolScribe](https://huggingface.co/yujieq/MolScribe) on Hugging Face,
revision `a0189776b7415b82795c7ee81eed311bf5c8724b`
(1,134,940,406 bytes, SHA-256
`6f0df56fa32b5ffc21f8c7f311ef333da522f590bf5622e966c6bcb1f2d9ea1d`).

MolScribe is by Yujie Qian et al.: <https://github.com/thomas0809/MolScribe>.

## How it was made

With [`scripts/ocsr/convert/convert_molscribe_fp16.py`](https://github.com/jgassens/ChemDraft/tree/main/scripts/ocsr/convert)
in the ChemDraft repository:

- keeps only what MolScribe loads (`args`, `encoder`, `decoder`) and drops the
  training state (optimizer, scheduler, step counter);
- converts float32 tensors to float16 and leaves every other tensor unchanged;
- fails if any value overflows float16.

The conversion is reproducible: running it again gives a byte-identical file.
`convert_molscribe_fp16.py verify` checks the result against the source.

## Accuracy check

Before release, both files were run through ChemDraft's recognition engine
(5-size vote) on 1,800 test pictures (real-world, drawn, and styled). The
float16 file gave the same answer as the float32 file on 1,787 pictures. Of
the 13 that changed, 11 went from one wrong answer to another, 1 went from a
wrong answer to no answer, and 1 became correct. No picture that the float32
file read correctly was read wrongly.

## License

MIT, the same license as MolScribe. See [LICENSE](LICENSE)
(Copyright (c) 2022 Yujie Qian).
