## 1. Install vs_temporalfix

Download and put the entire `vs_temporalfix` folder into your vapoursynth scripts folder, or your python site-packages folder.

You can also use pip for this and only do manual dependency installation: `pip install -U vs_temporalfix --no-deps`

<br />

## 2. Install Dependencies

### Temporalfix AI Model

* __TensorRT Backend:__
  * [vs-mlrt with TensorRT](https://github.com/AmusementClub/vs-mlrt)
  * `pip install numpy onnx`
* __CUDA/CPU Backend:__
  * [PyTorch with CUDA](https://pytorch.org/)
  * `pip install numpy`  

> [!TIP]
> If you only intend to use the TensorRT backend, you don't need to install the dependencies for the CUDA/CPU backend, and vice versa.

<br />

### Temporalfix Classic

* __Required:__
  * [vszip](https://github.com/dnjulek/vapoursynth-zip)
  * [akarin](https://github.com/Jaded-Encoding-Thaumaturgy/akarin-vapoursynth-plugin)
  * [mvtools](https://github.com/dubhatervapoursynth/vapoursynth-mvtools) *(release v24 or newer)*
  * [zsmooth](https://github.com/adworacz/zsmooth) *(release v0.14 or newer)*
  * [fillborders](https://github.com/dubhatervapoursynth/vapoursynth-fillborders)
  * [edgemasks](https://github.com/HolyWu/VapourSynth-EdgeMasks)

* __Optional:__
  * [mvtools-sf](https://github.com/IFeelBloated/vapoursynth-mvtools-sf) *(only needed for tr > 6)*
  * [fftw3.3](http://www.fftw.org/download.html) *(only needed for tr > 6)*  
      __Windows__: download and put `.dll` files in plugin folder next to mvtools-sf  
      __Linux__: via package manager e.g. `apt install libfftw3-dev` or compile from source

> [!TIP]
> * If you only intend to use Temporalfix Classic, you don't need to install the dependencies for the Temporalfix AI Model, and vice versa.
> * The plugin [mvtools-sf](https://github.com/IFeelBloated/vapoursynth-mvtools-sf) release r9 and the r10 pre-release are both supported.
> * The plugin [zsmooth](https://github.com/adworacz/zsmooth) requires a CPU with AVX2 support (roughly post 2014). If your CPU does not have support, remove zsmooth and replace it with the slightly slower fallbacks [temporalmedian](https://github.com/dubhater/vapoursynth-temporalmedian), [ctmf](https://github.com/HomeOfVapourSynthEvolution/VapourSynth-CTMF), and [rgvs](https://github.com/vapoursynth/vs-removegrain). This is not needed when installing zsmooth with pip.
