<!--
DEBUG INFORMATION (hidden):
-->

# Buffer Table (generated on 2026-11-18 07:52:13)

|Register|Feature|                     Type                     |                      Name                      |                                                                                                                                               File                                                                                                                                               |Shaders|                                 Struct Analysis                                |
|--------|-------|----------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|--------------------------------------------------------------------------------|
|   b0   |       |                   `cbuffer`                  |                  BC6HEncodeCB                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)                             | P+V+VR|                [Unmatched](#hlsl-bc6hencodecb-bc6hencodecshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   BlurBuffer                   |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L4)                             | P+V+VR|           [Unmatched](#hlsl-blurbuffer-backgroundblurhorizontalhlsl)           |
|   b0   |       |                   `cbuffer`                  |                   BlurBuffer                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L4)                               | P+V+VR|            [Unmatched](#hlsl-blurbuffer-backgroundblurverticalhlsl)            |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L17)                              | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurhcshlsl)           |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L17)                              | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurvcshlsl)           |
|   b0   |       |                   `cbuffer`                  |              ColorCorrectionParams             |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl#L1)                               | P+V+VR|         [Unmatched](#hlsl-colorcorrectionparams-colorcorrectioncshlsl)         |
|   b0   |       |                   `cbuffer`                  |                     CopyCB                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl#L8)                           | P+V+VR|                 [Unmatched](#hlsl-copycb-localshadowcopycshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   CullParams                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L4)                         | P+V+VR|                [Unmatched](#hlsl-cullparams-grasscullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                  DitherParams                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl#L3)                                          | P+V+VR|                   [Unmatched](#hlsl-ditherparams-copypshlsl)                   |
|   b0   |       |                   `cbuffer`                  |                 FocusParameters                |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L4)               | P+V+VR|                 [Unmatched](#hlsl-focusparameters-focuscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    HiZParams                   |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl#L9)                                     | P+V+VR|                   [Unmatched](#hlsl-hizparams-grasshizcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                 ImageParameters                |  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L14)  | P+V+VR|           [Unmatched](#hlsl-imageparameters-diffraction_imagecshlsl)           |
|   b0   |       |                   `cbuffer`                  |                 ImageParameters                |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L6)               | P+V+VR|                 [Unmatched](#hlsl-imageparameters-imagecshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                ImagingParameters               |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L13)              | P+V+VR|                                                                                |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L21)                       | P+V+VR|            [Unmatched](#hlsl-jittercb-depthrefractionupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L19)                        | P+V+VR|             [Unmatched](#hlsl-jittercb-underwatermaskupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                 LensParameters                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L21)                 | P+V+VR|                                                                                |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L24)         | P+V+VR|            [Unmatched](#hlsl-motionblurcb-motionblur_blurpasscshlsl)           |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L16)   | P+V+VR|         [Unmatched](#hlsl-motionblurcb-motionblur_horizontalpasscshlsl)        |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L16)     | P+V+VR|          [Unmatched](#hlsl-motionblurcb-motionblur_neighborpasscshlsl)         |
|   b0   |       |                   `cbuffer`                  |                  MotionBlurCB                  |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L16)     | P+V+VR|          [Unmatched](#hlsl-motionblurcb-motionblur_verticalpasscshlsl)         |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:397](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L397)                                                | P+V+VR|                    [Unmatched](#hlsl-perframe-rungrasshlsl)                    |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L14)                                   | P+V+VR|                   [Unmatched](#hlsl-perframe-hdroutputcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl#L9)                                 | P+V+VR|                 [Unmatched](#hlsl-perframe-uibrightnesscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L5)                           | P+V+VR|                [Unmatched](#hlsl-perframe-clusterbuildingcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                            [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L4)                            | P+V+VR|                [Unmatched](#hlsl-perframe-clustercullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   PerFrameCB                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L5)                          | P+V+VR|               [Unmatched](#hlsl-perframecb-collisionupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L140)                                             | P+V+VR|                 [Unmatched](#hlsl-pertechnique-distanttreehlsl)                |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:430](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L430)                                                  | P+V+VR|                   [Unmatched](#hlsl-pertechnique-effecthlsl)                   |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L24)                           | P+V+VR|       [Unmatched](#hlsl-pertechnique-isvolumetriclightinggeneratecshlsl)       |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L4)                            | P+V+VR|       [Unmatched](#hlsl-pertechnique-isvolumetriclightingraymarchcshlsl)       |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:540](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L540)                                                | P+V+VR|                  [Unmatched](#hlsl-pertechnique-lightinghlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L52)                                                 | P+V+VR|                  [Unmatched](#hlsl-pertechnique-particlehlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:298](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L298)                                                 | P+V+VR|                   [Unmatched](#hlsl-pertechnique-utilityhlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:361](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L361)                                                   | P+V+VR|                    [Unmatched](#hlsl-pertechnique-waterhlsl)                   |
|   b0   |       |                   `cbuffer`                  |                   RCASConfig                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L26)                                      | P+V+VR|                     [Unmatched](#hlsl-rcasconfig-rcashlsl)                     |
|   b0   |       |                   `cbuffer`                  |                 ShadowUpdateCB                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L4)                            | P+V+VR|              [Unmatched](#hlsl-shadowupdatecb-shadowupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                    SpdParams                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L48)                                           | P+V+VR|                      [Unmatched](#hlsl-spdparams-spdhlsl)                      |
|   b0   |       |                   `cbuffer`                  |            SpecularMapFilterSettings           |                     [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L17)                     | P+V+VR|      [Unmatched](#hlsl-specularmapfiltersettings-specularirradiancecshlsl)     |
|   b0   |       |                   `cbuffer`                  |                  SunMaskParams                 |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl#L4)                             | P+V+VR|            [Unmatched](#hlsl-sunmaskparams-adaptationsunmaskpshlsl)            |
|   b0   |       |                   `cbuffer`                  |                   UpdateData                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L28)                           | P+V+VR|                [Unmatched](#hlsl-updatedata-capturecommonhlsli)                |
|   b0   |       |                   `cbuffer`                  |                  UpscalingData                 |                                [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L3)                                | P+V+VR|              [Unmatched](#hlsl-upscalingdata-encodetexturescshlsl)             |
|   b0   |       |                   `cbuffer`                  |                 VolumetricFogCB                |               [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli#L6)               | P+V+VR|          [Unmatched](#hlsl-volumetricfogcb-volumetricfogcscommonhlsli)         |
|   b1   |       |                   `cbuffer`                  |                 AutoExposureCB                 |                   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:101](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L101)                   | P+V+VR|                [Unmatched](#hlsl-autoexposurecb-compositepshlsl)               |
|   b1   |       |                   `cbuffer`                  |                 AutoExposureCB                 |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/common.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/common.hlsli#L1)              | P+V+VR|                  [Unmatched](#hlsl-autoexposurecb-commonhlsli)                 |
|   b1   |       |                   `cbuffer`                  |                     BloomCB                    |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L12)                         | P+V+VR|                     [Unmatched](#hlsl-bloomcb-bloomcshlsl)                     |
|   b1   |       |                   `cbuffer`                  |                     BloomCB                    |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl#L19)                         | P+V+VR|                     [Unmatched](#hlsl-bloomcb-bloompshlsl)                     |
|   b1   |       |                   `cbuffer`                  |                    BorderCB                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L7)                           | P+V+VR|                    [Unmatched](#hlsl-bordercb-bordercshlsl)                    |
|   b1   |       |                   `cbuffer`                  |                    BorderCB                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border\_clear\_mv.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border_clear_mv.cs.hlsl#L5)                  | P+V+VR|                [Unmatched](#hlsl-bordercb-border_clear_mvcshlsl)               |
|   b1   |       |                   `cbuffer`                  |                    CameraCB                    |                             [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli#L3)                             | P+V+VR|                     [Unmatched](#hlsl-cameracb-camerahlsli)                    |
|   b1   |       |                   `cbuffer`                  |              CameraTableParameters             |             [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L187)             | P+V+VR|              [Unmatched](#hlsl-cameratableparameters-tracecshlsl)              |
|   b1   |       |                   `cbuffer`                  |                     ColorCB                    |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl#L16)                 | P+V+VR|                                                                                |
|   b1   |       |                   `cbuffer`                  |                  CopyConstants                 |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl#L5)                                    | P+V+VR|                   [Unmatched](#hlsl-copyconstants-copypshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                 DispatchParams                 |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L87)                        | P+V+VR|              [Unmatched](#hlsl-dispatchparams-grasscullingcshlsl)              |
|   b1   |       |                   `cbuffer`                  |                      DoFCB                     |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L153)                               | P+V+VR|                       [Unmatched](#hlsl-dofcb-dofcshlsl)                       |
|   b1   |       |                   `cbuffer`                  |                      DoFCB                     |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L16)                            | P+V+VR|                     [Unmatched](#hlsl-dofcb-dof_sparsehlsl)                    |
|   b1   |       |                   `cbuffer`                  |               EngineLocalShadowCB              |      [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L23)      | P+V+VR|    [Unmatched](#hlsl-enginelocalshadowcb-volumetricfoglightscatteringcshlsl)   |
|   b1   |       |                   `cbuffer`                  |               ExposureParameters               |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli#L5)                | P+V+VR|               [Unmatched](#hlsl-exposureparameters-exposurehlsli)              |
|   b1   |       |                   `cbuffer`                  |               GhostWaveParameters              |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L7)            | P+V+VR|             [Unmatched](#hlsl-ghostwaveparameters-ghost_wavecshlsl)            |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L29)                 | P+V+VR|                    [Unmatched](#hlsl-glarecb-aperturecshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L26)                | P+V+VR|                   [Unmatched](#hlsl-glarecb-compositecshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl#L19)                      | P+V+VR|                      [Unmatched](#hlsl-glarecb-fftcshlsl)                      |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L22)                 | P+V+VR|                    [Unmatched](#hlsl-glarecb-multiplycshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L29)                      | P+V+VR|                      [Unmatched](#hlsl-glarecb-psfcshlsl)                      |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L6)                  | P+V+VR|                    [Unmatched](#hlsl-glarecb-tearfilmcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                     GlareCB                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L19)                | P+V+VR|                   [Unmatched](#hlsl-glarecb-thresholdcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                      LUTCB                     |                                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl#L12)                                | P+V+VR|                       [Unmatched](#hlsl-lutcb-lutpshlsl)                       |
|   b1   |       |                   `cbuffer`                  |               LensFlareConstants               |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L13)                    | P+V+VR|              [Unmatched](#hlsl-lensflareconstants-lensflarecshlsl)             |
|   b1   |       |                   `cbuffer`                  |               LensFlareConstants               |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L40)                | P+V+VR|            [Unmatched](#hlsl-lensflareconstants-lensflare_fftcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                 LocalExposureCB                |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L14)            | P+V+VR|             [Unmatched](#hlsl-localexposurecb-localexposurecshlsl)             |
|   b1   |       |                   `cbuffer`                  |                    PerFrame                    |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L16)                            | P+V+VR|                   [Unmatched](#hlsl-perframe-raymarchcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerFrameSSS                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli#L13)                          | P+V+VR|                  [Unmatched](#hlsl-perframesss-ssscommonhlsli)                 |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:437](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L437)                                                  | P+V+VR|                    [Unmatched](#hlsl-permaterial-effecthlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:547](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L547)                                                | P+V+VR|                   [Unmatched](#hlsl-permaterial-lightinghlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:477](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L477)                                                | P+V+VR|                   [Unmatched](#hlsl-permaterial-rungrasshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:307](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L307)                                                 | P+V+VR|                   [Unmatched](#hlsl-permaterial-utilityhlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L370)                                                   | P+V+VR|                    [Unmatched](#hlsl-permaterial-waterhlsl)                    |
|   b1   |       |                   `cbuffer`                  |                     SSGICB                     |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L26)                                    | P+V+VR|                      [Unmatched](#hlsl-ssgicb-commonhlsli)                     |
|   b1   |       |                   `cbuffer`                  |                   SunRaysData                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L18)                                      | P+V+VR|                  [Unmatched](#hlsl-sunraysdata-sunrayspshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L23)                              | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurhcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L23)                              | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurvcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L8)                           | P+V+VR|               [Unmatched](#hlsl-vldata-applyvolumetricrayspshlsl)              |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L11)                           | P+V+VR|               [Unmatched](#hlsl-vldata-blurvolumetricrayscshlsl)               |
|   b1   |       |                   `cbuffer`                  |                   VignetteCB                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl#L8)                       | P+V+VR|                  [Unmatched](#hlsl-vignettecb-vignettepshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                  WindowBuffer                  |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L4)                              | P+V+VR|           [Unmatched](#hlsl-windowbuffer-backgroundblurcompositehlsl)          |
|   b10  |       |                   `cbuffer`                  |                   BonesBuffer                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L9)                                           | P+V+VR|                   [Unmatched](#hlsl-bonesbuffer-skinnedhlsli)                  |
|   b11  |       |                   `cbuffer`                  |               AlphaTestRefBuffer               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:613](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L613)                                                | P+V+VR|               [Unmatched](#hlsl-alphatestrefbuffer-lightinghlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:128](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L128)                                             | P+V+VR|                [Unmatched](#hlsl-alphatestrefcb-distanttreehlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L425)                                                  | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-effecthlsl)                  |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:404](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L404)                                                | P+V+VR|                 [Unmatched](#hlsl-alphatestrefcb-rungrasshlsl)                 |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:227](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L227)                                                     | P+V+VR|                    [Unmatched](#hlsl-alphatestrefcb-skyhlsl)                   |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L327)                                                 | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-utilityhlsl)                 |
|   b11  |       |                   `cbuffer`                  |              IndexedTexcoordBuffer             |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:136](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L136)                                                  | P+V+VR|               [Unmatched](#hlsl-indexedtexcoordbuffer-effecthlsl)              |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L133)                                             | P+V+VR|                   [Unmatched](#hlsl-perframe-distanttreehlsl)                  |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli#L7)                                       | P+V+VR|                  [Unmatched](#hlsl-perframe-framebufferhlsli)                  |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L100)                                                  | P+V+VR|                    [Unmatched](#hlsl-vs_perframe-effecthlsl)                   |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:127](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L127)                                                | P+V+VR|                   [Unmatched](#hlsl-vs_perframe-lightinghlsl)                  |
|   b13  |       |                   `cbuffer`                  |                   GrassBucket                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:109](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L109)                                                | P+V+VR|                   [Unmatched](#hlsl-grassbucket-rungrasshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                 LocalExposureCB                |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L41)                    | P+V+VR|               [Unmatched](#hlsl-localexposurecb-compositepshlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L63)                                            | P+V+VR|                [Unmatched](#hlsl-pergeometry-bloodsplatterhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L51)                                              | P+V+VR|                 [Unmatched](#hlsl-pergeometry-distanttreehlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:444](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L444)                                                  | P+V+VR|                    [Unmatched](#hlsl-pergeometry-effecthlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L45)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isalphablendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L20)                                       | P+V+VR|              [Unmatched](#hlsl-pergeometry-isapplyreflectionshlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L30)                                | P+V+VR|          [Unmatched](#hlsl-pergeometry-isapplyvolumetriclightinghlsl)          |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L19)                                                   | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isblurhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L20)                   | P+V+VR|    [Unmatched](#hlsl-pergeometry-iscompositelensflarevolumetriclightinghlsl)   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L20)                                                   | P+V+VR|                    [Unmatched](#hlsl-pergeometry-iscopyhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L25)                                           | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdepthoffieldhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L18)                                           | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdoublevisionhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L21)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isdownsamplehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L15)                                                    | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isexphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L32)                                                    | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ishdrhlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L20)                                            | P+V+VR|                [Unmatched](#hlsl-pergeometry-isiblensflarehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L29)                                      | P+V+VR|             [Unmatched](#hlsl-pergeometry-islightingcompositehlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L16)                                               | P+V+VR|                  [Unmatched](#hlsl-pergeometry-islocalmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L15)                                                    | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ismaphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L43)                                                  | P+V+VR|                   [Unmatched](#hlsl-pergeometry-isnoisehlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L16)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isradialblurhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L25)                                  | P+V+VR|           [Unmatched](#hlsl-pergeometry-isreflectionsraytracinghlsl)           |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L20)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isrefractionhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L16)                                                | P+V+VR|                  [Unmatched](#hlsl-pergeometry-issaoblurhlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L16)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaocamerazhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L30)                                           | P+V+VR|                [Unmatched](#hlsl-pergeometry-issaocompositehlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L16)                                              | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaominifyhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L21)                                            | P+V+VR|                [Unmatched](#hlsl-pergeometry-issimplecolorhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L21)                                                | P+V+VR|                  [Unmatched](#hlsl-pergeometry-issnowssshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L30)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-istemporalaahlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L15)                              | P+V+VR|         [Unmatched](#hlsl-pergeometry-isupsampledynamicresolutionhlsl)         |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L17)                                     | P+V+VR|             [Unmatched](#hlsl-pergeometry-isvolumetriclightinghlsl)            |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L26)                                             | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterblendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L71)                                      | P+V+VR|             [Unmatched](#hlsl-pergeometry-iswaterdisplacementhlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L15)                                              | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterflowhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L18)                                               | P+V+VR|                  [Unmatched](#hlsl-pergeometry-isworldmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L38)                                                | P+V+VR|                  [Unmatched](#hlsl-pergeometry-lensflarehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:593](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L593)                                                | P+V+VR|                   [Unmatched](#hlsl-pergeometry-lightinghlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:277](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L277)                                                | P+V+VR|                   [Unmatched](#hlsl-pergeometry-particlehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:74](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L74)                                                 | P+V+VR|                   [Unmatched](#hlsl-pergeometry-rungrasshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:222](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L222)                                                     | P+V+VR|                     [Unmatched](#hlsl-pergeometry-skyhlsl)                     |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:313](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L313)                                                 | P+V+VR|                   [Unmatched](#hlsl-pergeometry-utilityhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:388](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L388)                                                   | P+V+VR|                    [Unmatched](#hlsl-pergeometry-waterhlsl)                    |
|   b3   |       |                   `cbuffer`                  |                   CompositeCB                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:183](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L183)                   | P+V+VR|                 [Unmatched](#hlsl-compositecb-compositepshlsl)                 |
|   b3   |       |                   `cbuffer`                  |                 StrictLightData                |                             [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L14)                             | P+V+VR|                                                                                |
|   b3   |       |                   `cbuffer`                  |                   TreeWindCB                   |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli#L9)                                        | P+V+VR|                   [Unmatched](#hlsl-treewindcb-treewindhlsli)                  |
|   b4   |       |                   `cbuffer`                  |                    PerShader                   |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli:102](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli#L102)                                     | P+V+VR|                  [Unmatched](#hlsl-pershader-permutationhlsli)                 |
|   b5   |       |                   `cbuffer`                  |                  GhostChannel                  |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L17)                    | P+V+VR|                    [Unmatched](#hlsl-ghostchannel-beamhlsl)                    |
|   b5   |       |                   `cbuffer`                  |                  GhostChannel                  |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L8)                    | P+V+VR|                    [Unmatched](#hlsl-ghostchannel-ghosthlsl)                   |
|   b5   |       |                   `cbuffer`                  |             GrassCollisionPerFrame             |                            [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli#L5)                            | P+V+VR|          [Unmatched](#hlsl-grasscollisionperframe-grasscollisionhlsli)         |
|   b5   |       |                   `cbuffer`                  |                   SharedData                   |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L13)                                       | P+V+VR|                  [Unmatched](#hlsl-shareddata-shareddatahlsli)                 |
|   b6   |       |                   `cbuffer`                  |                   FeatureData                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:541](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L541)                                      | P+V+VR|                                                                                |
|   b7   |       |                   `cbuffer`                  |                 SkinPerGeometry                |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L21)                                               | P+V+VR|                  [Unmatched](#hlsl-skinpergeometry-skinhlsli)                  |
|   b7   |       |                   `cbuffer`                  |                       cb7                      |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L120)                                                | P+V+VR|                       [Unmatched](#hlsl-cb7-rungrasshlsl)                      |
|   b8   |       |                   `cbuffer`                  |                       cb8                      |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:125](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L125)                                                | P+V+VR|                       [Unmatched](#hlsl-cb8-rungrasshlsl)                      |
|   b9   |       |                   `cbuffer`                  |               PreviousBonesBuffer              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L4)                                           | P+V+VR|               [Unmatched](#hlsl-previousbonesbuffer-skinnedhlsli)              |
|   s0   |       |                `SamplerState`                |                  AlbedoSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L11)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 ApertureSampler                |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L13)                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  BokehSampler                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L26)                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ColorSampler                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli#L13)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ColorSampler                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L9)                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 DensitySampler                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L1)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L14)                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L12)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L15)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L11)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L35)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               DisplaceMapSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L53)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              DisplaySamplerSampler             |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L55)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |           DownScaledBlurredHDRSampler          |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L12)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   EdgeSampler                  |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L7)                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 FlowmapSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L11)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               HeightMap01Sampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L50)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                HeightMapSampler                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L57)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L13)                                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L16)                                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L13)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L16)                                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L12)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L12)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L12)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L12)  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L9)    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   LinearClamp                  |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L4)               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L33)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L5)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L5)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L26)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L12)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl#L2)                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl#L2)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L10)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L1)       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L9)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L11)                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L10)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L10)                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl#L12)                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:181](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L181)                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:127](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L127)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L14)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L45)            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L20)         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L24)                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L8)          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L7)               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L15)              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L16)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L15)                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl#L4)                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 NoiseMapSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L39)                                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NormalSampler                 |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L14)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 OriginalSampler                |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L11)                                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               PointBorderSampler               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L14)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  PointSampler                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L9)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ReflectionSampler               |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:335](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L335)                                                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SSRSourceSampler                |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L12)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:382](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L382)                                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:374](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L374)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:214](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L214)                                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:280](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L280)                                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBloodColor                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L53)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                    SampColor                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L22)                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                    SampColor                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl#L29)                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampColorSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:374](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L374)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   SampDiffuse                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L124)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:256](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L256)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ShadowmapSampler                |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L5)                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl#L11)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L13)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L12)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L11)                                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L14)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                TintMask0Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L11)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 VLSourceSampler                |                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L14)                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   WrapSampler                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L23)                      | P+V+VR|                                                                                |
|   s0   |       |           `SamplerComparisonState`           |                comparisonSampler               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L25)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               currentFrameSampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L23)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 defaultSampler                 |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl#L6)                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  depthSampler                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L13)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               linear\_wrap\_sampler              |                     [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L25)                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                samplerPointClamp               |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L67)                                    | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              snowAlphaSpecSampler              |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L11)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L12)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L14)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L12)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L12)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L11)                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L14)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AdaptSampler                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L18)                                                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AvgLumSampler                 |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L14)                                                   | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BlendSampler                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L20)                                                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BloomSampler                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:182](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L182)                   | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 BlurredSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L14)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BorderSampler                 |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L10)                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BorderSampler                 |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L27)                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  ColorSampler                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L15)                                  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  DepthSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L13)                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 DiffuseSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L12)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               HeightMap02Sampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L51)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               IndLightingSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L13)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 LFSourceSampler                |                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L15)                   | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  MirrorSampler                 |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L46)            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L6)                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L6)                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L21)         | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              PreviousFrameSampler              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L15)                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           PreviousFrameSourceSampler           |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L14)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  RampsSampler                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L13)                                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                RefractionSampler               |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:336](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L336)                                                   | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   SAOSampler                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L15)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampBlendSampler                |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L215)                                                     | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 SampBloodAlpha                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L54)                                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampGrayscaleTexture              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:258](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L258)                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:383](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L383)                                                  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:281](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L281)                                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampShadowMaskSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:375](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L375)                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           SampTerrainParallaxSampler           |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:348](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L348)                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                ShadowMapSampler                |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L12)                                     | P+V+VR|                                                                                |
|   s1   |       |           `SamplerComparisonState`           |                  ShadowSampler                 |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L2)       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               ShadowmapVLSampler               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L6)                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L13)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L15)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                TintMask1Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L12)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                WaterMaskSampler                |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L13)                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 historySampler                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L24)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               samplerLinearClamp               |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L68)                                    | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  sceneSampler                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L12)                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               snowDiffuseSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L14)                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               uintStencilSampler               |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L16)                                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               waterHistorySampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L15)                                             | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SSRReflectionSampler              |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:345](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L345)                                                   | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SampProjDetailSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:413](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L413)                                                | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |                TintMask10Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L21)                                             | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |             RawSSRReflectionSampler            |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:346](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L346)                                                   | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |       SampCharacterLightProjNoiseSampler       |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:416](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L416)                                                | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |                TintMask11Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L22)                                             | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |     SampRimSoftLightWorldMapOverlaySampler     |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:417](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L417)                                                | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |                TintMask12Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L23)                                             | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |            SampLandLodBlend1Sampler            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:426](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L426)                                                | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |         SampWorldMapOverlaySnowSampler         |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:420](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L420)                                                | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |                TintMask13Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L24)                                             | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |              SampShadowMaskSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:432](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L432)                                                | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |                TintMask14Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L25)                                             | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |                  DetailSampler                 |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L40)                                               | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |            SampLandLodBlend2Sampler            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:427](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L427)                                                | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |             SampLandLodNoiseSampler            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:429](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L429)                                                | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |                TintMask15Sampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L26)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                   AvgSampler                   |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L22)                                                    | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L15)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L16)                                  | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               DisplacementSampler              |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:337](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L337)                                                   | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |            InverseRepartitionSampler           |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L7)                            | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                MainBufferSampler               |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L14)                                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  MasksSampler                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L14)                                            | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              MotionVectorsSampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L15)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampDepthSampler                |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:282](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L282)                                                 | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SampFlareColor                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L55)                                            | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              SampNoiseGradSampler              |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L216)                                                     | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNoiseSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:384](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L384)                                                  | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNormalSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L377)                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |        SampPrecipitationOcclusionTexture       |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:261](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L261)                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               SampSpecularSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:379](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L379)                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SpecularSampler                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L13)                                      | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                TintMask2Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L13)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                    VLSampler                   |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L16)                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  depthSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L16)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               motionBufferSampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L16)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              snowAlphaSpecSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L15)                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 velocitySampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L25)                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  AlphaSampler                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L17)                                  | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 AvgDepthSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L16)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 CubeMapSampler                 |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L338)                                                   | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  NoiseSampler                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L8)                            | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              NormalsSSRMaskSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L17)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               RepartitionSampler               |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L17)                                | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                   SAOSampler                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L14)                                      | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampDepthSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L385)                                                  | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  SampFlareHDR                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L56)                                            | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |             SampProjDiffuseSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L387)                                                | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampRMAOSSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:378](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L378)                                                | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              SampShadowMapSampler              |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:283](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L283)                                                 | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 SampTintSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:382](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L382)                                                | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               SampUnderwaterMask               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:262](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L262)                                                | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                TintMask3Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L14)                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               depthBufferSampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L17)                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  depthSampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L26)                                             | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   FogSampler                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L15)                                      | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   MaskSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L17)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |             NoiseGradSamplerSampler            |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L18)                                | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                Normals01Sampler                |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:339](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L339)                                                   | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                SampDetailSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:383](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L383)                                                | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                 SampEnvSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:391](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L391)                                                | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:386](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L386)                                                  | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |               SampParallaxSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:396](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L396)                                                | P+V+VR|                                                                                |
|   s4   |       |           `SamplerComparisonState`           |            SampShadowMapSamplerComp            |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:284](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L284)                                                 | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampSubsurfaceSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:379](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L379)                                                | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                TintMask4Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L15)                                             | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   maskSampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L27)                                             | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              snowSpecAlphaSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L18)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                waterMaskSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L18)                                             | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                DirDiffuseSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L16)                                      | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |              MotionVectorsSampler              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L19)                                | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                Normals02Sampler                |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:340](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L340)                                                   | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampEnvMaskSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:392](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L392)                                                | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                 SampFuzzSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:380](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L380)                                                | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                SampRMAOSSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:399](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L399)                                                | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampStencilSampler               |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:285](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L285)                                                 | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                TintMask5Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L16)                                             | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                  alphaSampler                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L28)                                             | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                shadowMaskSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L19)                                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |               DirSpecularSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L17)                                      | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                Normals03Sampler                |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:341](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L341)                                                   | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |              PreviousDepthSampler              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L20)                                | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                SSRSourceSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L20)                                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |               SampEmissiveSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:381](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L381)                                                | P+V+VR|                                                                                |
|   s6   |       |           `SamplerComparisonState`           |          SampFocusShadowMapSamplerComp         |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:286](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L286)                                                 | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                 SampGlowSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:402](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L402)                                                | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                TintMask6Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L17)                                             | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                  DepthSampler                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:342](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L342)                                                   | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:287](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L287)                                                 | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                ShadowMaskSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L18)                                      | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                TintMask7Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L18)                                             | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                 FlowMapSampler                 |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:343](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L343)                                                   | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                SampLayerSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:405](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L405)                                                | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |              SampProjNormalSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:407](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L407)                                                | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                TintMask8Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L19)                                             | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              FlowMapNormalsSampler             |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:344](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L344)                                                   | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              SampBackLightSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:410](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L410)                                                | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                SampColorSampler                |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L134)                                          | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                TintMask9Sampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L20)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    AlbedoTex                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L20)                                      | P+V+VR|                                                                                |
|   t0   |       |                   `Buffer`                   |                  AreaArguments                 |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L1)          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     BaseTex                    |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl#L1)                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |              BlurredShadowTexture              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L4)                           | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<BoundingBoxPacked>`    |             CollisionBoundingBoxes             |                         [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L26)                         | P+V+VR|           [Unmatched](#hlsl-boundingboxpacked-collisionupdatecshlsl)           |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L3)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L3)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                      Depth                     |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L13)              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L22)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L14)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L18)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L14)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L36)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L24)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border\_clear\_mv.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border_clear_mv.cs.hlsl#L1)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L9)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 DisplaceMapTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L64)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                DisplaySamplerTex               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L66)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |             DownScaledBlurredHDRTex            |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L16)                                            | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                EnvCaptureTexture               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L6)                            | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                   EnvTexture                   |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L6)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   FlowmapTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L13)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 HeightMap01Tex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L61)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  HeightMapTex                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L68)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L16)                                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L18)                                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L19)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L24)                                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L14)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L14)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L15)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L3)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L3)                               | P+V+VR|                                                                                |
|   t0   |       |         `StructuredBuffer<RayInput>`         |                    InputRays                   |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L30)              | P+V+VR|                     [Unmatched](#hlsl-rayinput-tracecshlsl)                    |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L6)                            | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L12)                             | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L11)                            | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L11)                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L1)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli#L12)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L8)                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  InputTexture                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L24)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/CopyDepthToSharedBufferPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/CopyDepthToSharedBufferPS.hlsl#L5)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  InputTexture                  |                            [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl#L5)                            | P+V+VR|                                                                                |
|   t0   |       |                   `Buffer`                   |                    Instances                   |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:98](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L98)                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                 LightScattering                |           [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L1)           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   NoiseMapTex                  |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L41)                                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    NormalTex                   |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L19)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   OriginalTex                  |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L13)                                                    | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                      Rays                      |                     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L5)                     | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                      Rays                      |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L2)                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   RaysTexture                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L16)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ReflectionTex                 |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:348](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L348)                                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                RefractionNormals               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L18)                       | P+V+VR|                                                                                |
|   t0   |       |           `StructuredBuffer<uint>`           |                 RequestedPlans                 |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L7)              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L16)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L10)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L3)   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                      Scene                     |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L1)               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SceneTex                    |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L10)                                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Source                     |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L32)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl#L13)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L17)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl#L1)                             | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  SourceTexture                 |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl#L1)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl#L1)                                    | P+V+VR|                                                                                |
|   t0   |       |      `StructuredBuffer<SparseBokehData>`     |                 SparseBokehList                |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L12)                            | P+V+VR|                [Unmatched](#hlsl-sparsebokehdata-dof_sparsehlsl)               |
|   t0   |       |              `Texture2D<float>`              |                    SpdSource                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L46)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                 SpecularTexture                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L10)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L15)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L13)                                                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L17)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                     TAAMask                    |                                [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L9)                                | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   TailSources                  |    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L3)    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                 TexApertureBase                |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L3)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:388](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L388)                                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:384](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L384)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:218](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L218)                                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:289](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L289)                                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TexBloodColor                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L58)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L7)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl#L16)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl#L9)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L12)                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:129](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L129)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |        [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L13)        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L41)            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                    TexColor                    |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl#L8)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L13)         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L17)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexColor                    |                       [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl#L6)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexColorSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:476](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L476)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                   TexComplexA                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L30)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                 TexDiffraction                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L22)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexDiffuse                   |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:126](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L126)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    TexHeight                   |                            [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L1)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TexHorizontal                 |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L12)     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                    TexIFFT\_R                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl#L3)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                    TexInput                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl#L14)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    TexScene                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L19)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_R                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L11)                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                TexSourceTexture                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:265](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L265)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexVelocity                  |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L12)   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexVertical                  |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L12)     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TintMask0Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L28)                                             | P+V+VR|                                                                                |
|   t0   |       |          `StructuredBuffer<float4>`          |                   TracedRays                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L39)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 UnderwaterMask                 |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L17)                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                    VBufferA                    |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L3)       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   VLSourceTex                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L17)                   | P+V+VR|                                                                                |
|   t0   |       |        `StructuredBuffer<ClusterAABB>`       |                    clusters                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L14)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 currentFrameTex                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L16)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    depthTex                    |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L17)                                                | P+V+VR|                                                                                |
|   t0   |       |                 `TextureCube`                |                  inputTexture                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L22)                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                snowAlphaSpecTex                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L14)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L14)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L22)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L14)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L15)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L13)                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L20)                                             | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L11)                                    | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L6)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<half4>`              |                   srcDiffuse                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L7)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   srcNDCDepth                  |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L18)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterNormal.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterNormal.cs.hlsl#L4)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L18)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 srcWorkingDepth                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L36)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     texSrc                     |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl#L4)                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AdaptTex                    |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L26)                                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AvgLumTex                   |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L17)                                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    BlendTex                    |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L28)                                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   BlueViolet                   |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L2)          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   BlueViolet                   |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L3)               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   BlurredTex                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L20)                                           | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |               CollisionInstances               |                         [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L28)                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    ColorTex                    |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L20)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L25)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 CustomAperture                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L13)                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L16)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    DepthTex                    |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L19)                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L4)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L4)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L2)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  DepthTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L4)                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   DiffuseTex                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L21)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  FlareTexture                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L25)                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 HeightMap02Tex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L62)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 IndLightingTex                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L16)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   LFSourceTex                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L18)                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |               LinearDepthTexture               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L7)                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    Material                    |           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L14)           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                NormalsWaterMask                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L10)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    Previous                    |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L14)              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |             PreviousFrameSourceTex             |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L18)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                PreviousFrameTex                |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L23)                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    RampsTex                    |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L17)                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |              RaymarchDepthTexture              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L5)                           | P+V+VR|                                                                                |
|   t1   |       |             `TextureCube<float4>`            |               ReflectionsTexture               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L7)                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  RefractionTex                 |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:349](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L349)                                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L23)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ShadowMapTex                  |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L15)                                     | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L9)                     | P+V+VR|                      [Unmatched](#hlsl-source-opticshlsli)                     |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L11)                | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                     Sources                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L3)                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L16)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L18)                                             | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<uint>`           |                    TailTiles                   |    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L4)    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 TexBlendSampler                |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:219](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L219)                                                     | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TexBloodAlpha                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L59)                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    TexBloom                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L21)                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexBloomIn                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L8)                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexBloomIn                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl#L17)                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                   TexComplexB                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L31)                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               TexGrayscaleTexture              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:267](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L267)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                    TexIFFT\_G                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl#L4)                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexIFFT\_RGB                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L20)                | P+V+VR|                                                                                |
|   t1   |       |              `Texture3D<float4>`             |                     TexLUT                     |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl#L10)                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexLandColor2Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:437](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L437)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                 TexLogLuminance                |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L42)            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float3>`             |                     TexLut                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl#L9)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:389](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L389)                                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:477](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L477)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:290](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L290)                                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_R                  |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L12)                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                TexPreviousFocus                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:130](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L130)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L385)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   TexVelocity                  |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L14)         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TintMask1Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L29)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                      UITex                     |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L11)                                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  WaterMaskTex                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L17)                                       | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<Source>`          |                WaveInputSources                |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L11)| P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   historyTex                   |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L17)                                             | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<Light>`          |                     lights                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L15)                           | P+V+VR|                      [Unmatched](#hlsl-light-commonhlsli)                      |
|   t1   |       |              `Texture2D<float4>`             |                    sceneTex                    |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L15)                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 snowDiffuseTex                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L18)                                                | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                      srcAo                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L7)                                 | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                  srcCurrDepth                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L8)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<half4>`              |               srcNormalRoughness               |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L12)                                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L37)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<uint4>`              |                 uintStencilTex                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L19)                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 waterHistoryTex                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L21)                                             | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                SSRReflectionTex                |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:358](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L358)                                                   | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  SsgiAoTexture                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L44)                                      | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                   TexCoCTile                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:139](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L139)                               | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |              TexLandNormal4Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:445](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L445)                                                | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TexProjDetail                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:514](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L514)                                                | P+V+VR|                                                                                |
|   t10  |       |          `StructuredBuffer<float4>`          |                  TexWaveKernel                 | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L5) | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TintMask10Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L38)                                             | P+V+VR|                                                                                |
|  t100  |       |              `Texture2D<float4>`             |                    Collision                   |                            [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli#L3)                            | P+V+VR|                                                                                |
|  t102  |       |      `StructuredBuffer<LocalShadowData>`     |                  LocalShadows                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L36)                             | P+V+VR|              [Unmatched](#hlsl-localshadowdata-lightlimitfixhlsli)             |
|  t105  |       |         `StructuredBuffer<QuadData>`         |                      Quad                      |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L26)                                   | P+V+VR|                 [Unmatched](#hlsl-quaddata-landscapeseamshlsli)                |
|  t106  |       |              `Texture2D<float4>`             |                     Color0                     |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L28)                                   | P+V+VR|                                                                                |
|  t107  |       |              `Texture2D<float4>`             |                     Normal0                    |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L29)                                   | P+V+VR|                                                                                |
|  t108  |       |              `Texture2D<float4>`             |                     Rmaos0                     |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L30)                                   | P+V+VR|                                                                                |
|  t109  |       |              `Texture2D<float4>`             |                     Color1                     |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L32)                                   | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |               RawSSRReflectionTex              |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:359](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L359)                                                   | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  SsgiYTexture                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L45)                                      | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |        TexCharacterLightProjNoiseSampler       |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:517](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L517)                                                | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                TexCoCTileDilated               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L140)                               | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |              TexLandNormal5Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:446](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L446)                                                | P+V+VR|                                                                                |
|   t11  |       |          `StructuredBuffer<float4>`          |                 TexWaveRegions                 | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L6) | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  TintMask11Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L39)                                             | P+V+VR|                                                                                |
|  t110  |       |              `Texture2D<float4>`             |                     Normal1                    |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L33)                                   | P+V+VR|                                                                                |
|  t111  |       |              `Texture2D<float4>`             |                     Rmaos1                     |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L34)                                   | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                 SsgiCoCgTexture                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:46](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L46)                                      | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                 TexGatherColor1                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:141](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L141)                               | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |              TexLandNormal6Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:447](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L447)                                                | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |      TexRimSoftLightWorldMapOverlaySampler     |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:518](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L518)                                                | P+V+VR|                                                                                |
|   t12  |       |          `StructuredBuffer<float4>`          |                 TexWaveSources                 | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L7) | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                  TintMask12Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L40)                                             | P+V+VR|                                                                                |
|  t120  |       |               `Buffer<float4>`               |                   VertexData                   |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli#L19)                                       | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |               SsgiSpecularTexture              |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L47)                                      | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |                 TexGatherColor2                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:142](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L142)                               | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |             TexLandLodBlend1Sampler            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:527](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L527)                                                | P+V+VR|                                                                                |
|   t13  |       |           `StructuredBuffer<uint>`           |                  TexWaveTiles                  | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_composite.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_composite.hlsli#L8) | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |          TexWorldMapOverlaySnowSampler         |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:521](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L521)                                                | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |                  TintMask13Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L41)                                             | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                 TexGatherColor3                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:143](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L143)                               | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:533](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L533)                                                | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                  TintMask14Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L42)                                             | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float>`              |                  TexGatherCoC1                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:144](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L144)                               | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |             TexLandLodBlend2Sampler            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:528](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L528)                                                | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |             TexLandLodNoiseSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:530](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L530)                                                | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |                  TintMask15Tex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L43)                                             | P+V+VR|                                                                                |
|   t16  |       |              `Texture2D<float>`              |                  TexGatherCoC2                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:145](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L145)                               | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float4>`             |                  DepthTexture                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:568](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L568)                                      | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                 TexDepthSampler                |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:274](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L274)                                                     | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                  TexGatherCoC3                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:146](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L146)                               | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float2>`             |                 SharedShadowMap                |                      [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/VolumetricShadows.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/VolumetricShadows.hlsli#L9)                      | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float>`              |                TexReduceCoCInput               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:147](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L147)                               | P+V+VR|                                                                                |
|   t19  |       |          `StructuredBuffer<float4>`          |                  BokehSamples                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:151](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L151)                               | P+V+VR|                                                                                |
|   t19  |       |              `Texture3D<float4>`             |  ExponentialHeightFogIntegratedLightScattering |               [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli#L17)               | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                      Area0                     |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L3)          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     AvgTex                     |                                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L30)                                                    | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                   CoreWeights                  |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L5)   | P+V+VR|                                                                                |
|   t2   |       |             `TextureCube<float4>`            |                 DefaultCubemap                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L8)                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                    DepthTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L21)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L21)                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                  DepthTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:131](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L131)                               | P+V+VR|                                                                                |
|   t2   |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L17)                               | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-updateprobescshlsl)        |
|   t2   |       |              `Texture2D<float4>`             |                 DisplacementTex                |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:350](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L350)                                                   | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                       HiZ                      |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L100)                       | P+V+VR|                                                                                |
|   t2   |       |                   `Buffer`                   |                 InstanceRecords                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:101](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L101)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture1D<float>`              |              InverseRepartitionTex             |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L12)                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |             LightScatteringHistory             |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L5)       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  MainBufferTex                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L18)                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MaskTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L6)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MaskTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L5)                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    MasksTex                    |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L18)                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                MotionVectorMask                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L11)                               | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L19)                                             | P+V+VR|                                                                                |
|   t2   |       |         `StructuredBuffer<GhostPath>`        |                      Paths                     |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L36)                 | P+V+VR|                    [Unmatched](#hlsl-ghostpath-opticshlsli)                    |
|   t2   |       |              `Texture2D<float4>`             |                   SpecularTex                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L22)                                      | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |              SurfaceNormalization              |       [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl:266](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl#L266)       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |             TexDepthUtilitySampler             |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:291](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L291)                                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    TexFlare                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L25)                    | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TexFlareColor                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L60)                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                    TexIFFT\_B                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl#L5)                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |              TexLandColor3Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:438](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L438)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float2>`             |                TexLuminanceGrid                |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L43)            | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float3>`             |                    TexLut3D                    |                                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl#L10)                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 TexNeighborMax                 |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L15)         | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexNoiseGradSampler              |                                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:220](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L220)                                                     | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 TexNoiseSampler                |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L390)                                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L387)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |        TexPrecipitationOcclusionTexture        |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:270](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L270)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_G                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L13)                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexSpecularSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:480](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L480)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TintMask2Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L30)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |                      VLTex                     |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L24)                                | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                 WaveSourceInput                |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L14)| P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    depthTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L24)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 motionBufferTex                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L22)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                snowAlphaSpecTex                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L19)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                  srcCurrNormal                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L9)                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                     srcIlY                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L8)                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L38)                                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   velocityTex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L18)                                             | P+V+VR|                                                                                |
|   t20  |       |              `Texture2D<float4>`             |                Glint2023NoiseMap               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli#L7)                                 | P+V+VR|                                                                                |
|   t22  |       |              `Texture3D<float4>`             |ExponentialHeightFogIntegratedLightScatteringFar|               [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli#L18)               | P+V+VR|                                                                                |
|   t25  |       |             `TextureCube<float>`             |               CloudShadowsTexture              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli#L8)                                | P+V+VR|                                                                                |
|   t26  |       |             `TextureCube<float>`             |             CloudSelfShadowTexture             |                               [skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli#L11)                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L4)                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L6)                       | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    AlphaTex                    |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L22)                                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                      Area1                     |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L4)          | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   AvgDepthTex                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L22)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |            ConservativeDepthTexture            |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L6)       | P+V+VR|                                                                                |
|   t3   |       |             `TextureCube<float4>`            |                   CubeMapTex                   |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:351](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L351)                                                   | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    DepthMask                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L12)                               | P+V+VR|                                                                                |
|   t3   |       |                   `Buffer`                   |                 GrassInstances                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:103](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L103)                                                | P+V+VR|                                                                                |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L10)                    | P+V+VR|                       [Unmatched](#hlsl-job-opticshlsli)                       |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L21)                | P+V+VR|                                                                                |
|   t3   |       |            `StructuredBuffer<Job>`           |                      Jobs                      |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L4)                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float3>`             |                  MasksTexture                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L13)                                      | P+V+VR|                                                                                |
|   t3   |       |              `Texture3D<float>`              |                    NoiseTex                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L13)                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                NormalsSSRMaskTex               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L25)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture1D<float4>`             |                 RepartitionTex                 |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L25)                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L23)                                      | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint2>`          |                   SliceTable                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:102](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L102)                       | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                  SourceRegions                 |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L6)   | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                SourceWaveKernel                | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L3) | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint>`           |                  TailWorkTiles                 |    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L6)    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |               TexBlurredLuminance              |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L44)            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                   TexCoCInput                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:132](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L132)                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    TexDepth                    |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L16)         | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexDepthSamplerEffect             |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:391](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L391)                                                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   TexFlareHDR                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L61)                                            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    TexGlare                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L29)                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexLandColor4Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:439](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L439)                                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_G                  |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L14)                 | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexProjDiffuseSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:488](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L488)                                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:388](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L388)                                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexTintSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:483](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L483)                                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                TexUnderwaterMask               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:271](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L271)                                                | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  TintMask3Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L31)                                             | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                  WaveBoundary                  | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_boundary.hlsli:86](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_boundary.hlsli#L86) | P+V+VR|                                                                                |
|   t3   |       |          `StructuredBuffer<float4>`          |                 WaveTileRegions                | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L9) | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 depthBufferTex                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L23)                                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    depthTex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L19)                                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half2>`              |                    srcIlCoCg                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L9)                                 | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     srcIlY                     |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L14)                                    | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half3>`              |                   srcPrevGeo                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L10)                          | P+V+VR|                                                                                |
|   t30  |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                         [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L17)                         | P+V+VR|                                                                                |
|   t31  |       |             `TextureCube<float3>`            |                   EnvTexture                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L18)                         | P+V+VR|                                                                                |
|   t35  |       |           `StructuredBuffer<Light>`          |                     lights                     |                             [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L24)                             | P+V+VR|                                                                                |
|   t36  |       |           `StructuredBuffer<uint>`           |                    lightList                   |                             [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L25)                             | P+V+VR|                                                                                |
|   t37  |       |         `StructuredBuffer<LightGrid>`        |                    lightGrid                   |                             [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L26)                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                      Area2                     |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L5)          | P+V+VR|                                                                                |
|   t4   |       |        `StructuredBuffer<CullBucket>`        |                     Buckets                    |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:85](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L85)                        | P+V+VR|                [Unmatched](#hlsl-cullbucket-grasscullingcshlsl)                |
|   t4   |       |          `StructuredBuffer<Bundle>`          |                     Bundles                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L11)                    | P+V+VR|                      [Unmatched](#hlsl-bundle-opticshlsli)                     |
|   t4   |       |          `StructuredBuffer<Bundle>`          |                     Bundles                    |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L5)                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L23)                                      | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     FogTex                     |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L24)                                      | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     MaskTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L23)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               NoiseGradSamplerTex              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L26)                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  NormalTexture                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L7)                       | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  Normals01Tex                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:352](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L352)                                                   | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |          PrevConservativeDepthTexture          |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L7)       | P+V+VR|                                                                                |
|   t4   |       |          `StructuredBuffer<float2>`          |                PupilCoordinates                |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L37)                | P+V+VR|                                                                                |
|   t4   |       |             `TextureCube<float4>`            |                SkyReflectionTex                |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L23)                                  | P+V+VR|                                                                                |
|   t4   |       |     `StructuredBuffer<DiffractionSource>`    |                     Sources                    |  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L11)  | P+V+VR|          [Unmatched](#hlsl-diffractionsource-diffraction_imagecshlsl)          |
|   t4   |       |                   `Buffer`                   |                  TailDispatch                  |    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_tail.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_tail.cs.hlsl#L7)    | P+V+VR|                                                                                |
|   t4   |       |           `StructuredBuffer<float>`          |                  TexAdaptation                 |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L33)                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                TexDetailSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:484](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L484)                                                | P+V+VR|                                                                                |
|   t4   |       |             `TextureCube<float4>`            |                  TexEnvSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:492](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L492)                                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:392](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L392)                                                  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexLandColor5Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:440](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L440)                                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexParallaxSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:497](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L497)                                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                  TexSceneFFT\_B                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L15)                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexSubsurfaceSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L390)                                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  TintMask4Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L32)                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     maskTex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L20)                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                snowSpecAlphaTex                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L26)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<half4>`              |                  srcGiSpecular                 |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L10)                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                    srcIlCoCg                   |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L15)                                    | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  srcMotionVec                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L11)                          | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                 srcZenithDepth                 |                                [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L8)                                | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  waterMaskTex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L24)                                             | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  ApertureField                 |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L12)                    | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  DirDiffuseTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L25)                                      | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<float>`          |               ExposureAdaptation               |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli#L4)                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  GhostFresnel                  |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L6)                    | P+V+VR|                                                                                |
|   t5   |       |           `StructuredBuffer<float>`          |            GrassTextureNormalLength            |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:106](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L106)                                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L27)                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  Normals02Tex                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:353](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L353)                                                   | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float3>`             |               ReflectanceTexture               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L29)                                      | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                TexEnvMaskSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:493](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L493)                                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                   TexFarBlur                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L134)                               | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexFuzzSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:392](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L392)                                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |              TexLandColor6Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:441](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L441)                                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float>`              |               TexLocalExposureLog              |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L37)                    | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float2>`             |                  TexPSF\_FFT\_B                  |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L16)                 | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:500](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L500)                                                | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<uint4>`              |                TexStencilSampler               |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:294](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L294)                                                 | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  TintMask5Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L33)                                             | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    alphaTex                    |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L21)                                             | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  shadowMaskTex                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L27)                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    srcPrevY                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L41)                                      | P+V+VR|                                                                                |
|   t50  |       |               `Texture3D<sh2>`               |              SkylightingProbeArray             |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L15)                                 | P+V+VR|                                                                                |
|   t51  |       |               `Texture3D<uint>`              |            SkylightingProbeCoverage            |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L23)                                 | P+V+VR|                                                                                |
|   t52  |       |              `Texture2D<float>`              |             SkylightingZenithDepth             |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L24)                                 | P+V+VR|                                                                                |
|   t53  |       |              `Texture3D<float>`              |           ShadowVisibilityProbeArray           |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L29)                                 | P+V+VR|                                                                                |
|   t55  |       |              `Texture2D<float4>`             |           TerrainBlendingMaskTexture           |                          [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/TerrainBlending.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/TerrainBlending.hlsli#L5)                          | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 DirSpecularTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L26)                                      | P+V+VR|                                                                                |
|   t6   |       |             `TextureCube<float3>`            |                   EnvTexture                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L30)                                      | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  Normals03Tex                  |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:354](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L354)                                                   | P+V+VR|                                                                                |
|   t6   |       |          `StructuredBuffer<float4>`          |                    PlanTable                   |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L4)              | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                PreviousDepthTex                |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L28)                                | P+V+VR|                                                                                |
|   t6   |       |           `StructuredBuffer<uint>`           |                   RasterQuads                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L7)                     | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L28)                                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |               TexEmissiveSampler               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:394](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L394)                                                | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 TexGlowSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:503](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L503)                                                | P+V+VR|                                                                                |
|   t6   |       |              `Texture3D<float2>`             |                TexLuminanceGrid                |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L38)                    | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                   TexNearBlur                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:135](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L135)                               | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  TintMask6Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L34)                                             | P+V+VR|                                                                                |
|   t6   |       |               `Texture2D<half>`              |                    srcPrevAo                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L13)                          | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |                   srcPrevCoCg                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L42)                                      | P+V+VR|                                                                                |
|   t60  |       |              `Texture2D<float2>`             |               ShadowHeightTexture              |                            [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/TerrainShadows.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/TerrainShadows.hlsli#L3)                            | P+V+VR|                                                                                |
|   t65  |       |              `Texture2D<float4>`             |                  WaterCaustics                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/WaterEffects/WaterCaustics.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WaterEffects/WaterCaustics.hlsli#L1)                               | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:355](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L355)                                                   | P+V+VR|                                                                                |
|   t7   |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L31)                                      | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  ShadowMaskTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L27)                                      | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float>`              |               TexBlurredLuminance              |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L39)                    | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:296](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L296)                                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |               TexPostSmoothInput               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:136](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L136)                               | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  TintMask7Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L35)                                             | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                srcPrevGISpecular               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L43)                                      | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<half4>`              |                   srcPrevIlY                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L14)                          | P+V+VR|                                                                                |
|   t70  |       |              `Texture2D<float4>`             |               TexPrecipOcclusion               |                           [skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli#L13)                           | P+V+VR|                                                                                |
|   t71  |       |              `Texture2D<float4>`             |               TexSkinExtraSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:536](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L536)                                                | P+V+VR|                                                                                |
|   t72  |       |              `Texture2D<float4>`             |               TexSkinDetailNormal              |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L39)                                               | P+V+VR|                                                                                |
|   t73  |       |              `Texture2D<float>`              |                 TexTangentShift                |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/Hair/Hair.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Hair/Hair.hlsli#L11)                                               | P+V+VR|                                                                                |
|   t74  |       |              `Texture2D<float4>`             |              TexSkinWetnessSampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:537](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L537)                                                | P+V+VR|                                                                                |
|   t76  |       |               `Texture2D<sh2>`               |                  EnvIBLTexture                 |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L16)                                                 | P+V+VR|                                                                                |
|   t77  |       |               `Texture2D<sh2>`               |                  SkyIBLTexture                 |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L17)                                                 | P+V+VR|                                                                                |
|   t78  |       |             `TextureCube<float4>`            |             StaticDiffuseIBLTexture            |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L18)                                                 | P+V+VR|                                                                                |
|   t79  |       |             `TextureCube<float4>`            |            StaticSpecularIBLTexture            |                                                 [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L19)                                                 | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                   FlowMapTex                   |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:356](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L356)                                                   | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                  TexBokehShape                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:137](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L137)                               | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexLandNormal2Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:443](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L443)                                                | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                 TexLayerSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:506](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L506)                                                | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexProjNormalSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:508](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L508)                                                | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                  TintMask8Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L36)                                             | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float2>`             |                    srcNormal                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L44)                                      | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<half2>`              |                  srcPrevIlCoCg                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L15)                          | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |           TexLandDisplacement0Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:458](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L458)                                                | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |               TexRaindropNormals               |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:274](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L274)                                                | P+V+VR|                                                                                |
|   t81  |       |              `Texture2D<float4>`             |           TexLandDisplacement1Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:459](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L459)                                                | P+V+VR|                                                                                |
|   t82  |       |              `Texture2D<float4>`             |           TexLandDisplacement2Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:460](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L460)                                                | P+V+VR|                                                                                |
|   t83  |       |              `Texture2D<float4>`             |           TexLandDisplacement3Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:461](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L461)                                                | P+V+VR|                                                                                |
|   t84  |       |              `Texture2D<float4>`             |           TexLandDisplacement4Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:462](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L462)                                                | P+V+VR|                                                                                |
|   t85  |       |              `Texture2D<float4>`             |           TexLandDisplacement5Sampler          |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:463](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L463)                                                | P+V+VR|                                                                                |
|   t87  |       |              `Texture2D<float4>`             |              TexLandRMAOS2Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:466](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L466)                                                | P+V+VR|                                                                                |
|   t88  |       |              `Texture2D<float4>`             |              TexLandRMAOS3Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:467](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L467)                                                | P+V+VR|                                                                                |
|   t89  |       |              `Texture2D<float4>`             |              TexLandRMAOS4Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:468](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L468)                                                | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                FlowMapNormalsTex               |                                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:357](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L357)                                                   | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |               TexBackLightSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:511](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L511)                                                | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float>`              |                   TexCoCHalf                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:138](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L138)                               | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |              TexLandNormal3Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:444](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L444)                                                | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                  TintMask9Tex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L37)                                             | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<half4>`              |                srcPrevGISpecular               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L16)                          | P+V+VR|                                                                                |
|   t90  |       |              `Texture2D<float4>`             |              TexLandRMAOS5Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:469](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L469)                                                | P+V+VR|                                                                                |
|   t91  |       |              `Texture2D<float4>`             |              TexLandRMAOS6Sampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:470](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L470)                                                | P+V+VR|                                                                                |
|   t92  |       |              `Texture2D<float4>`             |              TexLandTHDisp0Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:449](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L449)                                                | P+V+VR|                                                                                |
|   t93  |       |              `Texture2D<float4>`             |              TexLandTHDisp1Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:450](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L450)                                                | P+V+VR|                                                                                |
|   t94  |       |              `Texture2D<float4>`             |              TexLandTHDisp2Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:451](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L451)                                                | P+V+VR|                                                                                |
|   t95  |       |              `Texture2D<float4>`             |              TexLandTHDisp3Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:452](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L452)                                                | P+V+VR|                                                                                |
|   t96  |       |              `Texture2D<float4>`             |              TexLandTHDisp4Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:453](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L453)                                                | P+V+VR|                                                                                |
|   t97  |       |              `Texture2D<float4>`             |              TexLandTHDisp5Sampler             |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:454](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L454)                                                | P+V+VR|                                                                                |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli#L34)                                   | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-shadowsamplinghlsli)       |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |      [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L39)      | P+V+VR|[Unmatched](#hlsl-directionalshadowlightdata-volumetricfoglightscatteringcshlsl)|
|   u0   |       |             `RWTexture2D<float>`             |               BlendedDepthTexture              |                                [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/DepthBlend.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/DepthBlend.hlsl#L1)                                | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<Source>`         |                   Candidates                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L12)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    Collision                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L30)                         | P+V+VR|                                                                                |
|   u0   |       |                   `Buffer`                   |                    Compacted                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:105](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L105)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |            ConservativeDepthTexture            |     [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl#L3)     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L15)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L2)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Dest                      |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L33)                                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                      Focus                     |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L16)              | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    HDROutput                   |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L12)                                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                       HiZ                      |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl#L4)                                     | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<sh2>`              |                   IBLTexture                   |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L7)                                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Image                     |  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L13)  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Image                     |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L5)               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |            IntegratedLightScattering           |           [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L2)           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                 LightScattering                |       [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L8)       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     MainRW                     |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L16)                                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  MotionTexture                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border\_clear\_mv.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border_clear_mv.cs.hlsl#L3)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L7)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L7)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputRW                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L1)                  | P+V+VR|                                                                                |
|   u0   |       |        `RWStructuredBuffer<RayOutput>`       |                   OutputRays                   |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L31)              | P+V+VR|                    [Unmatched](#hlsl-rayoutput-tracecshlsl)                    |
|   u0   |       |             `RWTexture2D<float>`             |                  OutputTexture                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L8)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl#L8)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L4)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                    [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L11)                    | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                            [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl#L6)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl#L3)                      | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                   PlanStatus                   |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L5)              | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                RWBufferHistogram               |        [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L10)        | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                      RWLUT                     |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl:883](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/colorgrading.hlsl#L883)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexAperture                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L27)                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexAperture                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L4)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  RWTexBloomOut                 |                         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L10)                         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexColor                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L34)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexComplex                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L33)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_R                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L13)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                 RWTexHorizontal                |   [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L13)   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                RWTexNeighborMax                |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L13)     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    RWTexOut                    |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:122](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L122)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    RWTexOut                    |         [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L17)         | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                   RWTexOutput                  |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L48)            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexOutput                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L22)                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexOutput                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl#L17)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_R                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L25)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                   RWTexPacked                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/pack.cs.hlsl#L7)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_R                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L18)                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |               RWTexShadowHeights               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L2)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  RWTexVertical                 |     [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L13)     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  ReactiveMask                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L14)                               | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     Result                     |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl#L2)                        | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      SSSRW                     |                       [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L1)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     SpdMip1                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L29)                                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      UITex                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl#L7)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                    VBufferA                    |              [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogMaterialCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogMaterialCS.hlsl#L3)              | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |               WaveBoundaryOutput               | [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_boundary.hlsli:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_boundary.hlsli#L87) | P+V+VR|                                                                                |
|   u0   |       |         `RWStructuredBuffer<float4>`         |                WaveSourceOutput                |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L13)| P+V+VR|                                                                                |
|   u0   |       |       `RWStructuredBuffer<ClusterAABB>`      |                    clusters                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L27)                          | P+V+VR|                   [Unmatched](#hlsl-clusteraabb-commonhlsli)                   |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                lightIndexCounter               |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L17)                           | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<half>`             |                      outAo                     |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L12)                                | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                    outDepth0                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L20)                         | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture3D<sh2>`              |                  outProbeArray                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L19)                               | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                  outRadiance0                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L20)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                outRadianceDisocc               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L18)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    tex\_noise                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/noisegen.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/noisegen.cs.hlsl#L1)                                 | P+V+VR|                                                                                |
|   u1   |       |                   `Buffer`                   |                      Args                      |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:107](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L107)                       | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                      Atlas                     |           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L16)           | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                   GhostTiles                   |          [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/area.resolve.cs.hlsl#L7)          | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                   GhostTiles                   |               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/resolve.cs.hlsl#L5)               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                  MotionTexture                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L5)                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |           NormalTAAMaskSpecularMaskRW          |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L17)                                      | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                     OutRays                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L17)                | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<float>`         |               RWBufferAdaptation               |        [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/histogram.cs.hlsl#L11)        | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                     RWFocus                    |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:123](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L123)                               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_G                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L14)                | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture3D<float2>`            |               RWTexLuminanceGrid               |            [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L49)            | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_G                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L26)                      | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_G                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L19)                 | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<Source>`         |                    Selected                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L13)                | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                     SpdMip2                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L30)                                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |           TransparencyCompositionMask          |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L15)                               | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                 WaveTileOutput                 |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L15)| P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                 lightIndexList                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L18)                           | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture3D<uint>`             |               outAccumFramesArray              |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L20)                               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                    outDepth1                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L21)                         | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                     outIlY                     |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L18)                                    | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<half4>`             |                     outIlY                     |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L13)                                | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float3>`            |                  outRadiance1                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L21)                       | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                      outY                      |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L48)                                      | P+V+VR|                                                                                |
|   u10  |       |             `RWTexture2D<float>`             |                    SpdMip11                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L40)                                           | P+V+VR|                                                                                |
|   u11  |       |             `RWTexture2D<float>`             |                    SpdMip12                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L41)                                           | P+V+VR|                                                                                |
|   u12  |       |                   `Buffer`                   |                   SpdCounter                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L42)                                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |               MotionVectorOutput               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L16)                               | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                 MotionVectorsRW                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L18)                                      | P+V+VR|                                                                                |
|   u2   |       |           `RWStructuredBuffer<Job>`          |                     OutJobs                    |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L19)                | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float4>`            |                   OutMaterial                  |           [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L17)           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                    RWTexCoC                    |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L124)                               | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                   RWTexFFT\_B                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L15)                | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                   RWTexPSF\_B                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L27)                      | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                  RWTexResult\_B                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L20)                 | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                     SpdMip3                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L31)                                           | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                  WaveDispatch                  |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L16)| P+V+VR|                                                                                |
|   u2   |       |        `RWStructuredBuffer<LightGrid>`       |                    lightGrid                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L19)                           | P+V+VR|                    [Unmatched](#hlsl-lightgrid-commonhlsli)                    |
|   u2   |       |             `RWTexture2D<float2>`            |                     outCoCg                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L49)                                      | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                    outDepth2                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L22)                         | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    outIlCoCg                   |                                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L19)                                    | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<half2>`             |                    outIlCoCg                   |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L14)                                | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float3>`            |                  outRadiance2                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L22)                       | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                  outRemappedAo                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L20)                          | P+V+VR|                                                                                |
|   u2   |       |              `RWTexture3D<uint>`             |                outShadowBitmask                |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L21)                               | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                    Arguments                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L20)                | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                   DepthOutput                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L18)                               | P+V+VR|                                                                                |
|   u3   |       |  `RWStructuredBuffer<CaptureLightingState>`  |                  LightingState                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L22)                           | P+V+VR|           [Unmatched](#hlsl-capturelightingstate-capturecommonhlsli)           |
|   u3   |       |             `RWTexture2D<float4>`            |                  RWTexCoCTile                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:125](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L125)                               | P+V+VR|                                                                                |
|   u3   |       |                   `Buffer`                   |                 RasterArguments                |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L24)                | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                     SpdMip4                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L32)                                           | P+V+VR|                                                                                |
|   u3   |       |          `RWStructuredBuffer<uint>`          |                  WaveWorkTiles                 |[skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_sources.cs.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_sources.cs.hlsl#L17)| P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                    outDepth3                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L23)                         | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                  outGISpecular                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L50)                                      | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<half4>`             |                  outGiSpecular                 |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L15)                                | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float3>`            |                  outRadiance3                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L23)                       | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                 outRemappedIlY                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L21)                          | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture3D<float>`             |               outShadowVisibility              |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L22)                               | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<Bundle>`         |                   OutBundles                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L18)                | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float2>`         |               OutPupilCoordinates              |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L38)                | P+V+VR|                                                                                |
|   u4   |       |          `RWStructuredBuffer<uint>`          |                  PlanRequests                  |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L6)              | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                   RegionData                   |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L16)                | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                     SpdMip5                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L33)                                           | P+V+VR|                                                                                |
|   u4   |       |              `RWTexture3D<uint>`             |                   outCoverage                  |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L23)                               | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                    outDepth4                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L24)                         | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<half3>`             |                   outPrevGeo                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L51)                                      | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float3>`            |                  outRadiance4                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L24)                       | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float2>`            |                outRemappedIlCoCg               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L22)                          | P+V+VR|                                                                                |
|   u5   |       |          `RWStructuredBuffer<uint>`          |                 OutRasterQuads                 |                [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/flare.cs.hlsl#L23)                | P+V+VR|                                                                                |
|   u5   |       |         `RWStructuredBuffer<float4>`         |                   PlanOutput                   |              [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/planning.cs.hlsl#L3)              | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float>`             |                     SpdMip6                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L34)                                           | P+V+VR|                                                                                |
|   u5   |       |         `RWStructuredBuffer<float4>`         |                   WaveKernel                   |        [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl:79](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction.cs.hlsl#L79)        | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float4>`            |            outRemappedPrevGISpecular           |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L23)                          | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float>`             |                     SpdMip7                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L36)                                           | P+V+VR|                                                                                |
|   u7   |       |             `RWTexture2D<float>`             |                     SpdMip8                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L37)                                           | P+V+VR|                                                                                |
|   u8   |       |             `RWTexture2D<float>`             |                     SpdMip9                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L38)                                           | P+V+VR|                                                                                |
|   u9   |       |             `RWTexture2D<float>`             |                    SpdMip10                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L39)                                           | P+V+VR|                                                                                |

# Struct Comparison Results

***

## HLSL `PerGeometry` (BloodSplatter.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L63)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:140](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L140)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L51)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:128](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L128)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:133](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L133)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:100](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L100)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerTechnique` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:430](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L430)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:437](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L437)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:444](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L444)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `IndexedTexcoordBuffer` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:136](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L136)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L425)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISAlphaBlend.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L45)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISApplyReflections.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISApplyVolumetricLighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISBlur.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISCompositeLensFlareVolumetricLighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISCopy.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDepthOfField.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDoubleVision.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISDownsample.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISExp.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISHDR.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L32)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISIBLensFlare.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISLightingComposite.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISLocalMap.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISMap.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISNoise.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L43)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISRadialBlur.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISReflectionsRayTracing.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L25)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISRefraction.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L20)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOBlur.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOCameraZ.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOComposite.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSAOMinify.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSimpleColor.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISSnowSSS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISTemporalAA.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISUpsampleDynamicResolution.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISVolumetricLighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CBSize` (ISVolumetricLightingBlurHCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VLData` (ISVolumetricLightingBlurHCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CBSize` (ISVolumetricLightingBlurVCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VLData` (ISVolumetricLightingBlurVCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerTechnique` (ISVolumetricLightingGenerateCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `PerTechnique` (ISVolumetricLightingRaymarchCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterBlend.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterDisplacement.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L71)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWaterFlow.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `PerGeometry` (ISWorldMap.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (LensFlare.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L38)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:540](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L540)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:547](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L547)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 24
*   Status: Unmatched

***

## HLSL `PerGeometry` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:593](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L593)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 16
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:127](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L127)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefBuffer` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:613](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L613)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Particle.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L52)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (Particle.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:277](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L277)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:74](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L74)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `GrassBucket` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:109](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L109)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `cb7` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:120](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L120)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `cb8` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:125](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L125)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:397](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L397)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:404](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L404)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerMaterial` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:477](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L477)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `PerGeometry` (Sky.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:222](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L222)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Sky.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:227](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L227)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:298](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L298)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerMaterial` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:307](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L307)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:313](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L313)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L327)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:361](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L361)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerMaterial` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L370)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PerGeometry` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:388](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L388)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerFrame` (FrameBuffer.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `PerShader` (Permutation.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli:102](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli#L102)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `SharedData` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

## Composite Buffer: FeatureData

### HLSL `GrassLightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L44)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

### HLSL `CPMSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L62)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

### HLSL `CubemapCreatorSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L73)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `TerraOccSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:81](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L81)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

### HLSL `LightLimitFixSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:91](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L91)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `WetnessEffectsSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:103](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L103)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 41
*   Status: Unmatched

### HLSL `SkylightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:158](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L158)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

### HLSL `CloudShadowsSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L177)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `LODBlendingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:183](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L183)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `HairSpecularSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:195](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L195)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

### HLSL `TerrainVariationSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:218](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L218)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `IBLSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:225](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L225)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

### HLSL `ExtendedTranslucencySettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:241](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L241)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

### HLSL `LinearLightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:249](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L249)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 18
*   Status: Unmatched

### HLSL `ENBSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:272](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L272)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 104
*   Status: Unmatched

### HLSL `TerrainBlendingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:412](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L412)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `ExponentialHeightFogSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:418](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L418)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 45
*   Status: Unmatched

### HLSL `TruePBRSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:469](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L469)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

### HLSL `SkinData` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:477](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L477)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `HorizonFixSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:488](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L488)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `RainRefractionSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:494](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L494)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

### HLSL `ProceduralSunSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:505](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L505)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

### HLSL `ProceduralAuroraSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:522](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L522)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `PreviousBonesBuffer` (Skinned.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `BonesBuffer` (Skinned.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `HiZParams` (GrassHiZCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/GrassHiZCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SpdParams` (SPD.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/HiZ/SPD.hlsl#L48)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BC6HEncodeCB` (BC6HEncodeCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `UpdateData` (CaptureCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SpecularMapFilterSettings` (SpecularIrradianceCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `SunMaskParams` (AdaptationSunMaskPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/AdaptationSunMaskPS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `VLData` (ApplyVolumetricRaysPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VLData` (BlurVolumetricRaysCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L11)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `ColorCorrectionParams` (ColorCorrectionCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DitherParams` (CopyPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SunRaysData` (SunRaysPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L18)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `VolumetricFogCB` (VolumetricFogCSCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `EngineLocalShadowCB` (VolumetricFogLightScatteringCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L23)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrameCB` (CollisionUpdateCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `GrassCollisionPerFrame` (GrassCollision.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `CullParams` (GrassCullingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

***

## HLSL `DispatchParams` (GrassCullingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:87](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L87)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrame` (HDROutputCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

***

## HLSL `PerFrame` (UIBrightnessCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `PerFrame` (ClusterBuildingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrame` (ClusterCullingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CopyCB` (LocalShadowCopyCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `WindowBuffer` (BackgroundBlurComposite.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BlurBuffer` (BackgroundBlurHorizontal.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `BlurBuffer` (BackgroundBlurVertical.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `CopyConstants` (copy.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/copy.ps.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BorderCB` (border.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border.cs.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `BorderCB` (border\_clear\_mv.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border\_clear\_mv.cs.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Border/border_clear_mv.cs.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CameraCB` (camera.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Camera/camera.hlsli#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `BloomCB` (bloom.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.cs.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `BloomCB` (bloom.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/CODBloom/bloom.ps.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `LocalExposureCB` (composite.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L41)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `AutoExposureCB` (composite.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:101](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L101)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `CompositeCB` (composite.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl:183](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Composite/composite.ps.hlsl#L183)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `DoFCB` (dof.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L153)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 29
*   Status: Unmatched

***

## HLSL `DoFCB` (dof\_sparse.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 33
*   Status: Unmatched

***

## HLSL `AutoExposureCB` (common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/common.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/HistogramAutoExposure/common.hlsli#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `LensFlareConstants` (lensflare.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare.cs.hlsl#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 26
*   Status: Unmatched

***

## HLSL `LensFlareConstants` (lensflare\_fft.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare\_fft.cs.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LensFlare/lensflare_fft.cs.hlsl#L40)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 26
*   Status: Unmatched

***

## HLSL `LocalExposureCB` (localexposure.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LocalExposure/localexposure.cs.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 18
*   Status: Unmatched

***

## HLSL `LUTCB` (lut.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/LUT/lut.ps.hlsl#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_blurpass.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_blurpass.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_blurpass.cs.hlsl#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_horizontalpass.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_horizontalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_horizontalpass.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_neighborpass.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_neighborpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_neighborpass.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `MotionBlurCB` (motionblur\_verticalpass.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur\_verticalpass.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/MotionBlur/motionblur_verticalpass.cs.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `GlareCB` (aperture.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/aperture.cs.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 46
*   Status: Unmatched

***

## HLSL `GlareCB` (composite.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/composite.cs.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 46
*   Status: Unmatched

***

## HLSL `GlareCB` (fft.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/fft.cs.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `GlareCB` (multiply.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/multiply.cs.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `GlareCB` (psf.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/psf.cs.hlsl#L29)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 28
*   Status: Unmatched

***

## HLSL `GlareCB` (tearfilm.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/tearfilm.cs.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 31
*   Status: Unmatched

***

## HLSL `GlareCB` (threshold.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalGlare/threshold.cs.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 19
*   Status: Unmatched

***

## HLSL `GhostChannel` (beam.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `ExposureParameters` (exposure.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/exposure.hlsli#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `GhostChannel` (ghost.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GhostWaveParameters` (ghost\_wave.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost\_wave.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost_wave.cs.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

## Composite Buffer: LensParameters

### HLSL `Interface` (optics.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L5)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `ImageParameters` (diffraction\_image.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `FocusParameters` (focus.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/focus.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `ImageParameters` (image.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/image.cs.hlsl#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

## Composite Buffer: ImagingParameters

### HLSL `Surface` (trace.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L4)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `CameraTableParameters` (trace.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:187](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L187)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VignetteCB` (vignette.ps.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/Vignette/vignette.ps.hlsl#L8)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SSGICB` (common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 26
*   Status: Unmatched

***

## HLSL `PerFrame` (RaymarchCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L16)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 9
*   Status: Unmatched

***

## HLSL `SkinPerGeometry` (Skin.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerFrameSSS` (SSSCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli#L13)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `ShadowUpdateCB` (ShadowUpdate.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `TreeWindCB` (TreeWind.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TreeWind/TreeWind.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `JitterCB` (DepthRefractionUpscalePS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L21)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `UpscalingData` (EncodeTexturesCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `JitterCB` (UnderwaterMaskUpscalePS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L19)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `RCASConfig` (RCAS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `ISTAA_NeighborTap` (ISTemporalAA.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L111)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `ParticleSurface` (Particle.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:309](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L309)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FlowmapData` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:426](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L426)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `WaterNormalData` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:640](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L640)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DiffuseOutput` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:920](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L920)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `CullGroup` (GrassInstance.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/GrassInstance.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/GrassInstance.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `QuadData` (LandscapeSeams.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `DirectContext` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L12)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `IndirectContext` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L34)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DirectLightingOutput` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L41)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `IndirectLobeWeights` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L51)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `MaterialProperties` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L73)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 36
*   Status: Unmatched

***

## HLSL `ThinSurface` (PBR.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBR.hlsli:153](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBR.hlsli#L153)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FuzzLTC` (PBRMath.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBRMath.hlsli:223](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBRMath.hlsli#L223)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `FuzzLayer` (PBRMath.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBRMath.hlsli:233](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/PBRMath.hlsli#L233)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (ShadowSampling.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (VolumetricFogLightScatteringCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L31)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `DirectionalShadowLightData` (UpdateProbesCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `GlintCachedVars` (Glints2023.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli#L215)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `CaptureLightingState` (CaptureCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (ApplyVolumetricRaysPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (QuadVS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/QuadVS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/QuadVS.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (RaymarchVolumetricRaysPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_OUTPUT_POST` (SunRaysPS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L35)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `VS_INPUT_POST` (QuadVS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/QuadVS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/QuadVS.hlsl#L1)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `StochasticOffsets` (ExtendedMaterials.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `StochasticOffsets` (TerrainVariation.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DisplacementParams` (ExtendedMaterials.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExtendedMaterials/ExtendedMaterials.hlsli#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `BoundingBoxPacked` (CollisionUpdateCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L17)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `CullBucket` (GrassCullingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L55)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 25
*   Status: Unmatched

***

## HLSL `ClusterAABB` (Common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli#L24)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Light` (Common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 11
*   Status: Unmatched

***

## HLSL `LightGrid` (Common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/Common.hlsli#L30)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `LocalShadowData` (LightLimitFix.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L28)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FullscreenTriangleVSOutput` (fullscreen.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/fullscreen.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/fullscreen.hlsli#L6)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GTToneMappingCurveV2` (GT7ToneMapping.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli#L71)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

***

## HLSL `GT7ToneMapper` (GT7ToneMapping.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli:266](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/GT7ToneMapping.hlsli#L266)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `OpenDRTConfig` (OpenDRTConfig.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/OpenDRTConfig.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/OpenDRTConfig.hlsli#L4)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 72
*   Status: Unmatched

***

## HLSL `EncodingParams` (arri.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/renodx/color/arri.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/renodx/color/arri.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

***

## HLSL `ODTConfig` (aces.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/renodx/tonemap/aces.hlsl:203](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/ColorGrading/Include/renodx/tonemap/aces.hlsl#L203)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `FocusInfo` (dof.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:209](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L209)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `AdaptiveBokehSample` (dof.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl:647](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof.cs.hlsl#L647)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `SparseBokehData` (dof\_sparse.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L3)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `VertexOutput` (dof\_sparse.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L53)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PixelOutput` (dof\_sparse.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof\_sparse.hlsl:124](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/DoF/dof_sparse.hlsl#L124)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Vertex` (beam.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `Vertex` (ghost.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/ghost.hlsl#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

***

## HLSL `GhostColor` (beam.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl:322](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/beam.hlsl#L322)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Source` (optics.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L37)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `Job` (optics.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L47)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `Bundle` (optics.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `GhostPath` (optics.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensFlare/optics.hlsli#L14)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `DiffractionSource` (diffraction\_image.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction\_image.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/diffraction_image.cs.hlsl#L7)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `RayInput` (trace.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L22)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `RayOutput` (trace.cs.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/PostProcessing/PhysicalLensImaging/trace.cs.hlsl#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `StochasticCorner` (TerrainVariation.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli#L35)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `WallRainProjection` (WetnessEffects.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli:217](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli#L217)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `WallRainState` (WetnessEffects.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli:466](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli#L466)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `SurfaceWetnessState` (WetnessEffects.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli:569](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli#L569)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched
