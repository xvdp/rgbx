# Install Notes
Installation of has issues fails: to Fix, after install
```
mamba uninstall torch*
conda install pytorch==2.3.1 torchvision==0.18.1 torchaudio==2.3.1 pytorch-cuda=12.1 -c pytorch -c nvidia
pip install -U numpy==1.26.4 # or pin numpy <= 1.26.4 before reinstalling pytorch
```

# Gradio
* Added Save files to rgb2x demo 

## mytests
`/home/z/work24/gits/Diffusion/mysamples/rgbx/`

## rgb2x
* DKTA fails (not all results are convicing. DPX -> + LUT -> PNG -> no good result )
* others are ok

## x2rgb
* images need to be size == 0 (mod 8)
* larger images need more than 24G of RAM - device is not controllable in gradio

## Adding a prompt does nothing - see nasone

* TODO preprocess all images that will be run with 
```python
from imij import expand_to_mult
for im in ls():
    expand_to_mult(im, mult=8, color=1)
    # or
    crop_to_mult(im, mult=8, color=1)
```