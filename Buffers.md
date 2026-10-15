<!--
DEBUG INFORMATION (hidden):
-->

# Buffer Table (generated on 2026-10-15 12:44:34)

|Register|Feature|                     Type                     |                      Name                      |                                                                                                                                          File                                                                                                                                          |Shaders|                                 Struct Analysis                                |
|--------|-------|----------------------------------------------|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|--------------------------------------------------------------------------------|
|   b0   |       |                   `cbuffer`                  |                  BC6HEncodeCB                  |                        [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)                        | P+V+VR|                [Unmatched](#hlsl-bc6hencodecb-bc6hencodecshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   BlurBuffer                   |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L4)                        | P+V+VR|           [Unmatched](#hlsl-blurbuffer-backgroundblurhorizontalhlsl)           |
|   b0   |       |                   `cbuffer`                  |                   BlurBuffer                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L4)                          | P+V+VR|            [Unmatched](#hlsl-blurbuffer-backgroundblurverticalhlsl)            |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L17)                         | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurhcshlsl)           |
|   b0   |       |                   `cbuffer`                  |                     CBSize                     |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L17)                         | P+V+VR|            [Unmatched](#hlsl-cbsize-isvolumetriclightingblurvcshlsl)           |
|   b0   |       |                   `cbuffer`                  |              ColorCorrectionParams             |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl#L1)                          | P+V+VR|         [Unmatched](#hlsl-colorcorrectionparams-colorcorrectioncshlsl)         |
|   b0   |       |                   `cbuffer`                  |                     CopyCB                     |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LocalShadowCopyCS.hlsl#L8)                      | P+V+VR|                 [Unmatched](#hlsl-copycb-localshadowcopycshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   CullParams                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L5)                    | P+V+VR|                [Unmatched](#hlsl-cullparams-grasscullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                  DitherParams                  |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl#L3)                                     | P+V+VR|                   [Unmatched](#hlsl-ditherparams-copypshlsl)                   |
|   b0   |       |                   `cbuffer`                  |                    HiZParams                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl#L10)                       | P+V+VR|                   [Unmatched](#hlsl-hizparams-grasshizcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L21)                  | P+V+VR|            [Unmatched](#hlsl-jittercb-depthrefractionupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                    JitterCB                    |                   [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L19)                   | P+V+VR|             [Unmatched](#hlsl-jittercb-underwatermaskupscalepshlsl)            |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L338)                                           | P+V+VR|                    [Unmatched](#hlsl-perframe-rungrasshlsl)                    |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                              [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L14)                              | P+V+VR|                   [Unmatched](#hlsl-perframe-hdroutputcshlsl)                  |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                            [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl#L9)                            | P+V+VR|                 [Unmatched](#hlsl-perframe-uibrightnesscshlsl)                 |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L5)                      | P+V+VR|                [Unmatched](#hlsl-perframe-clusterbuildingcshlsl)               |
|   b0   |       |                   `cbuffer`                  |                    PerFrame                    |                       [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L4)                       | P+V+VR|                [Unmatched](#hlsl-perframe-clustercullingcshlsl)                |
|   b0   |       |                   `cbuffer`                  |                   PerFrameCB                   |                     [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L5)                     | P+V+VR|               [Unmatched](#hlsl-perframecb-collisionupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L111)                                        | P+V+VR|                 [Unmatched](#hlsl-pertechnique-distanttreehlsl)                |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L425)                                             | P+V+VR|                   [Unmatched](#hlsl-pertechnique-effecthlsl)                   |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L24)                      | P+V+VR|       [Unmatched](#hlsl-pertechnique-isvolumetriclightinggeneratecshlsl)       |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L4)                       | P+V+VR|       [Unmatched](#hlsl-pertechnique-isvolumetriclightingraymarchcshlsl)       |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:505](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L505)                                           | P+V+VR|                  [Unmatched](#hlsl-pertechnique-lightinghlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L38)                                            | P+V+VR|                  [Unmatched](#hlsl-pertechnique-particlehlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:279](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L279)                                            | P+V+VR|                   [Unmatched](#hlsl-pertechnique-utilityhlsl)                  |
|   b0   |       |                   `cbuffer`                  |                  PerTechnique                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:343](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L343)                                              | P+V+VR|                    [Unmatched](#hlsl-pertechnique-waterhlsl)                   |
|   b0   |       |                   `cbuffer`                  |                   RCASConfig                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L26)                                 | P+V+VR|                     [Unmatched](#hlsl-rcasconfig-rcashlsl)                     |
|   b0   |       |                   `cbuffer`                  |                 ShadowUpdateCB                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L4)                       | P+V+VR|              [Unmatched](#hlsl-shadowupdatecb-shadowupdatecshlsl)              |
|   b0   |       |                   `cbuffer`                  |                    SpdParams                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L47)                          | P+V+VR|                      [Unmatched](#hlsl-spdparams-spdhlsl)                      |
|   b0   |       |                   `cbuffer`                  |            SpecularMapFilterSettings           |                [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L15)                | P+V+VR|      [Unmatched](#hlsl-specularmapfiltersettings-specularirradiancecshlsl)     |
|   b0   |       |                   `cbuffer`                  |                   UpdateData                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L27)                      | P+V+VR|                [Unmatched](#hlsl-updatedata-capturecommonhlsli)                |
|   b0   |       |                   `cbuffer`                  |                  UpscalingData                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L3)                           | P+V+VR|              [Unmatched](#hlsl-upscalingdata-encodetexturescshlsl)             |
|   b0   |       |                   `cbuffer`                  |                 VolumetricFogCB                |          [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogCSCommon.hlsli#L6)          | P+V+VR|          [Unmatched](#hlsl-volumetricfogcb-volumetricfogcscommonhlsli)         |
|   b1   |       |                   `cbuffer`                  |                   CullBucket                   |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L42)                   | P+V+VR|                [Unmatched](#hlsl-cullbucket-grasscullingcshlsl)                |
|   b1   |       |                   `cbuffer`                  |               EngineLocalShadowCB              | [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L23) | P+V+VR|    [Unmatched](#hlsl-enginelocalshadowcb-volumetricfoglightscatteringcshlsl)   |
|   b1   |       |                   `cbuffer`                  |                    PerFrame                    |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L16)                       | P+V+VR|                   [Unmatched](#hlsl-perframe-raymarchcshlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerFrameSSS                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli#L12)                     | P+V+VR|                  [Unmatched](#hlsl-perframesss-ssscommonhlsli)                 |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:432](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L432)                                             | P+V+VR|                    [Unmatched](#hlsl-permaterial-effecthlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:512](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L512)                                           | P+V+VR|                   [Unmatched](#hlsl-permaterial-lightinghlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L385)                                           | P+V+VR|                   [Unmatched](#hlsl-permaterial-rungrasshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:288](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L288)                                            | P+V+VR|                   [Unmatched](#hlsl-permaterial-utilityhlsl)                   |
|   b1   |       |                   `cbuffer`                  |                   PerMaterial                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:352](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L352)                                              | P+V+VR|                    [Unmatched](#hlsl-permaterial-waterhlsl)                    |
|   b1   |       |                   `cbuffer`                  |                     SSGICB                     |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L26)                               | P+V+VR|                      [Unmatched](#hlsl-ssgicb-commonhlsli)                     |
|   b1   |       |                   `cbuffer`                  |                   SunRaysData                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L18)                                 | P+V+VR|                  [Unmatched](#hlsl-sunraysdata-sunrayspshlsl)                  |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L23)                         | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurhcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L23)                         | P+V+VR|            [Unmatched](#hlsl-vldata-isvolumetriclightingblurvcshlsl)           |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L8)                      | P+V+VR|               [Unmatched](#hlsl-vldata-applyvolumetricrayspshlsl)              |
|   b1   |       |                   `cbuffer`                  |                     VLData                     |                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L11)                      | P+V+VR|               [Unmatched](#hlsl-vldata-blurvolumetricrayscshlsl)               |
|   b1   |       |                   `cbuffer`                  |                  WindowBuffer                  |                         [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L4)                         | P+V+VR|           [Unmatched](#hlsl-windowbuffer-backgroundblurcompositehlsl)          |
|   b10  |       |                   `cbuffer`                  |                   BonesBuffer                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L9)                                      | P+V+VR|                   [Unmatched](#hlsl-bonesbuffer-skinnedhlsli)                  |
|   b11  |       |                   `cbuffer`                  |               AlphaTestRefBuffer               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:578](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L578)                                           | P+V+VR|               [Unmatched](#hlsl-alphatestrefbuffer-lightinghlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:99](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L99)                                         | P+V+VR|                [Unmatched](#hlsl-alphatestrefcb-distanttreehlsl)               |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:420](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L420)                                             | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-effecthlsl)                  |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:345](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L345)                                           | P+V+VR|                 [Unmatched](#hlsl-alphatestrefcb-rungrasshlsl)                 |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:185](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L185)                                                | P+V+VR|                    [Unmatched](#hlsl-alphatestrefcb-skyhlsl)                   |
|   b11  |       |                   `cbuffer`                  |                 AlphaTestRefCB                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:308](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L308)                                            | P+V+VR|                  [Unmatched](#hlsl-alphatestrefcb-utilityhlsl)                 |
|   b11  |       |                   `cbuffer`                  |              IndexedTexcoordBuffer             |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:131](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L131)                                             | P+V+VR|               [Unmatched](#hlsl-indexedtexcoordbuffer-effecthlsl)              |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:104](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L104)                                        | P+V+VR|                   [Unmatched](#hlsl-perframe-distanttreehlsl)                  |
|   b12  |       |                   `cbuffer`                  |                    PerFrame                    |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/FrameBuffer.hlsli#L7)                                  | P+V+VR|                  [Unmatched](#hlsl-perframe-framebufferhlsli)                  |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:95](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L95)                                              | P+V+VR|                    [Unmatched](#hlsl-vs_perframe-effecthlsl)                   |
|   b12  |       |                   `cbuffer`                  |                   VS\_PerFrame                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:122](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L122)                                           | P+V+VR|                   [Unmatched](#hlsl-vs_perframe-lightinghlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L63)                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-bloodsplatterhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L43)                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-distanttreehlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:439](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L439)                                             | P+V+VR|                    [Unmatched](#hlsl-pergeometry-effecthlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L45)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isalphablendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L20)                                  | P+V+VR|              [Unmatched](#hlsl-pergeometry-isapplyreflectionshlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L29)                           | P+V+VR|          [Unmatched](#hlsl-pergeometry-isapplyvolumetriclightinghlsl)          |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L19)                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isblurhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L20)              | P+V+VR|    [Unmatched](#hlsl-pergeometry-iscompositelensflarevolumetriclightinghlsl)   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L20)                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-iscopyhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L25)                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdepthoffieldhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L18)                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-isdoublevisionhlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L21)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isdownsamplehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L15)                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-isexphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L31)                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ishdrhlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L20)                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-isiblensflarehlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L29)                                 | P+V+VR|             [Unmatched](#hlsl-pergeometry-islightingcompositehlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L16)                                          | P+V+VR|                  [Unmatched](#hlsl-pergeometry-islocalmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L15)                                               | P+V+VR|                    [Unmatched](#hlsl-pergeometry-ismaphlsl)                    |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L43)                                             | P+V+VR|                   [Unmatched](#hlsl-pergeometry-isnoisehlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L16)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isradialblurhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L24)                             | P+V+VR|           [Unmatched](#hlsl-pergeometry-isreflectionsraytracinghlsl)           |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L20)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-isrefractionhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L16)                                           | P+V+VR|                  [Unmatched](#hlsl-pergeometry-issaoblurhlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L16)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaocamerazhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L30)                                      | P+V+VR|                [Unmatched](#hlsl-pergeometry-issaocompositehlsl)               |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L16)                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-issaominifyhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L21)                                       | P+V+VR|                [Unmatched](#hlsl-pergeometry-issimplecolorhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L21)                                           | P+V+VR|                  [Unmatched](#hlsl-pergeometry-issnowssshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L30)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-istemporalaahlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L15)                         | P+V+VR|         [Unmatched](#hlsl-pergeometry-isupsampledynamicresolutionhlsl)         |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L17)                                | P+V+VR|             [Unmatched](#hlsl-pergeometry-isvolumetriclightinghlsl)            |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L26)                                        | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterblendhlsl)                |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L71)                                 | P+V+VR|             [Unmatched](#hlsl-pergeometry-iswaterdisplacementhlsl)             |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L15)                                         | P+V+VR|                 [Unmatched](#hlsl-pergeometry-iswaterflowhlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L18)                                          | P+V+VR|                  [Unmatched](#hlsl-pergeometry-isworldmaphlsl)                 |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L38)                                           | P+V+VR|                  [Unmatched](#hlsl-pergeometry-lensflarehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:558](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L558)                                           | P+V+VR|                   [Unmatched](#hlsl-pergeometry-lightinghlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:238](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L238)                                           | P+V+VR|                   [Unmatched](#hlsl-pergeometry-particlehlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L67)                                            | P+V+VR|                   [Unmatched](#hlsl-pergeometry-rungrasshlsl)                  |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:180](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L180)                                                | P+V+VR|                     [Unmatched](#hlsl-pergeometry-skyhlsl)                     |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:294](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L294)                                            | P+V+VR|                   [Unmatched](#hlsl-pergeometry-utilityhlsl)                   |
|   b2   |       |                   `cbuffer`                  |                   PerGeometry                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L370)                                              | P+V+VR|                    [Unmatched](#hlsl-pergeometry-waterhlsl)                    |
|   b3   |       |                   `cbuffer`                  |                 StrictLightData                |                        [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L14)                        | P+V+VR|                                                                                |
|   b4   |       |                   `cbuffer`                  |                    PerShader                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli:97](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli#L97)                                 | P+V+VR|                  [Unmatched](#hlsl-pershader-permutationhlsli)                 |
|   b5   |       |                   `cbuffer`                  |             GrassCollisionPerFrame             |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli#L5)                       | P+V+VR|          [Unmatched](#hlsl-grasscollisionperframe-grasscollisionhlsli)         |
|   b5   |       |                   `cbuffer`                  |                   SharedData                   |                                   [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L9)                                   | P+V+VR|                  [Unmatched](#hlsl-shareddata-shareddatahlsli)                 |
|   b6   |       |                   `cbuffer`                  |                   FeatureData                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:482](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L482)                                 | P+V+VR|                                                                                |
|   b7   |       |                   `cbuffer`                  |                 SkinPerGeometry                |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L21)                                          | P+V+VR|                  [Unmatched](#hlsl-skinpergeometry-skinhlsli)                  |
|   b7   |       |                   `cbuffer`                  |                       cb7                      |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:96](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L96)                                            | P+V+VR|                       [Unmatched](#hlsl-cb7-rungrasshlsl)                      |
|   b8   |       |                   `cbuffer`                  |                  LLPerGeometry                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Color.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Color.hlsli#L10)                                       | P+V+VR|                   [Unmatched](#hlsl-llpergeometry-colorhlsli)                  |
|   b8   |       |                   `cbuffer`                  |                       cb8                      |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:101](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L101)                                           | P+V+VR|                       [Unmatched](#hlsl-cb8-rungrasshlsl)                      |
|   b9   |       |                   `cbuffer`                  |               PreviousBonesBuffer              |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Skinned.hlsli#L4)                                      | P+V+VR|               [Unmatched](#hlsl-previousbonesbuffer-skinnedhlsli)              |
|   s0   |       |                `SamplerState`                |                  AlbedoSampler                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L11)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 DensitySampler                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L1)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L13)                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L12)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L15)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L11)                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  DepthSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L35)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               DisplaceMapSampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L53)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              DisplaySamplerSampler             |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L55)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |           DownScaledBlurredHDRSampler          |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L12)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 FlowmapSampler                 |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L11)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               HeightMap01Sampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L50)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                HeightMapSampler                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:57](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L57)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L13)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L16)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L13)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L15)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L12)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L12)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  ImageSampler                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L12)                                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L33)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L5)                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L5)                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L25)                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L10)                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl#L2)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L10)                                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L1)  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L9)                                     | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L10)                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L10)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                         [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L10)                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L16)                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                   [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L15)                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  LinearSampler                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl#L4)                 | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 NoiseMapSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L39)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  NormalSampler                 |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L14)                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 OriginalSampler                |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L11)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               PointBorderSampler               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L14)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  PointSampler                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L9)                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ReflectionSampler               |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:317](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L317)                                              | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SSRSourceSampler                |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L12)                                  | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L377)                                             | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:322](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L322)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:172](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L172)                                                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBaseSampler                |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:261](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L261)                                            | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 SampBloodColor                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:53](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L53)                                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampColorSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L338)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   SampDiffuse                  |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:95](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L95)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                SampSourceTexture               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:217](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L217)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                ShadowmapSampler                |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L5)                       | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl#L11)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  SourceSampler                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L13)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L12)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L11)                                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                   Src0Sampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L14)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                TintMask0Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L11)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 VLSourceSampler                |              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L14)              | P+V+VR|                                                                                |
|   s0   |       |           `SamplerComparisonState`           |                comparisonSampler               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L23)                          | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               currentFrameSampler              |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L23)                                        | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                 defaultSampler                 |                   [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/RaymarchVolumetricRaysPS.hlsl#L6)                   | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  depthSampler                  |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L13)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |               linear\_wrap\_sampler              |                [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L23)                | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                samplerPointClamp               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L67)                               | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |              snowAlphaSpecSampler              |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L11)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L12)                                           | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L14)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L12)                                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L12)                                      | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L11)                         | P+V+VR|                                                                                |
|   s0   |       |                `SamplerState`                |                  sourceSampler                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L14)                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AdaptSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L17)                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  AvgLumSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L14)                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  BlendSampler                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L19)                                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 BlurredSampler                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L14)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  ColorSampler                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L15)                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  DepthSampler                  |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L13)                                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 DiffuseSampler                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L12)                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               HeightMap02Sampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:51](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L51)                                 | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               IndLightingSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L13)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 LFSourceSampler                |              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L15)              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L6)                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  PointSampler                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L6)                          | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              PreviousFrameSampler              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L14)                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           PreviousFrameSourceSampler           |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L14)                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  RampsSampler                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L13)                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                RefractionSampler               |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:318](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L318)                                              | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   SAOSampler                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L15)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampBlendSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:173](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L173)                                                | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 SampBloodAlpha                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:54](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L54)                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampGrayscaleTexture              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:219](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L219)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:378](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L378)                                             | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                SampNormalSampler               |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:262](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L262)                                            | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |              SampShadowMaskSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:323](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L323)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |           SampTerrainParallaxSampler           |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:312](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L312)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                ShadowMapSampler                |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L12)                                | P+V+VR|                                                                                |
|   s1   |       |           `SamplerComparisonState`           |                  ShadowSampler                 |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L2)  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               ShadowmapVLSampler               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L6)                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L13)                                      | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                   Src1Sampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L15)                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                TintMask1Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L12)                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                WaterMaskSampler                |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L13)                                  | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                 historySampler                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L24)                                        | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               samplerLinearClamp               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L68)                               | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |                  sceneSampler                  |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L12)                                         | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               snowDiffuseSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L14)                                           | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               uintStencilSampler               |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L16)                                       | P+V+VR|                                                                                |
|   s1   |       |                `SamplerState`                |               waterHistorySampler              |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L15)                                        | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SSRReflectionSampler              |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L327)                                              | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |              SampProjDetailSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:377](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L377)                                           | P+V+VR|                                                                                |
|   s10  |       |                `SamplerState`                |                TintMask10Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L21)                                        | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |             RawSSRReflectionSampler            |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:328](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L328)                                              | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |       SampCharacterLightProjNoiseSampler       |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:380](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L380)                                           | P+V+VR|                                                                                |
|   s11  |       |                `SamplerState`                |                TintMask11Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L22)                                        | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |     SampRimSoftLightWorldMapOverlaySampler     |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:381](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L381)                                           | P+V+VR|                                                                                |
|   s12  |       |                `SamplerState`                |                TintMask12Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L23)                                        | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |            SampLandLodBlend1Sampler            |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:390](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L390)                                           | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |         SampWorldMapOverlaySnowSampler         |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:384](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L384)                                           | P+V+VR|                                                                                |
|   s13  |       |                `SamplerState`                |                TintMask13Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L24)                                        | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |              SampShadowMaskSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:396](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L396)                                           | P+V+VR|                                                                                |
|   s14  |       |                `SamplerState`                |                TintMask14Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L25)                                        | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |            SampLandLodBlend2Sampler            |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:391](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L391)                                           | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |             SampLandLodNoiseSampler            |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:393](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L393)                                           | P+V+VR|                                                                                |
|   s15  |       |                `SamplerState`                |                TintMask15Sampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L26)                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                   AvgSampler                   |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L21)                                               | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L15)                                      | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  DepthSampler                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L16)                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               DisplacementSampler              |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:319](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L319)                                              | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |            InverseRepartitionSampler           |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L7)                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                MainBufferSampler               |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L14)                                  | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  MasksSampler                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L14)                                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              MotionVectorsSampler              |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L15)                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampDepthSampler                |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:263](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L263)                                            | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SampFlareColor                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:55](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L55)                                       | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              SampNoiseGradSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:174](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L174)                                                | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNoiseSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:379](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L379)                                             | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                SampNormalSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:325](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L325)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |        SampPrecipitationOcclusionTexture       |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:222](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L222)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               SampSpecularSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:343](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L343)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 SpecularSampler                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L13)                                 | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                TintMask2Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L13)                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                    VLSampler                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L15)                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                  depthSampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L16)                                      | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |               motionBufferSampler              |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L16)                                        | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |              snowAlphaSpecSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L15)                                           | P+V+VR|                                                                                |
|   s2   |       |                `SamplerState`                |                 velocitySampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L25)                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  AlphaSampler                  |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L17)                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 AvgDepthSampler                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L16)                                      | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 CubeMapSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:320](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L320)                                              | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  NoiseSampler                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L8)                       | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              NormalsSSRMaskSampler             |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L17)                                      | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               RepartitionSampler               |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L16)                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                   SAOSampler                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L14)                                 | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampDepthSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:380](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L380)                                             | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  SampFlareHDR                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:56](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L56)                                       | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |             SampProjDiffuseSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:351](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L351)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                SampRMAOSSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:326](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L326)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |              SampShadowMapSampler              |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:264](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L264)                                            | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                 SampTintSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:346](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L346)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               SampUnderwaterMask               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:223](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L223)                                           | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                TintMask3Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L14)                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |               depthBufferSampler               |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L17)                                        | P+V+VR|                                                                                |
|   s3   |       |                `SamplerState`                |                  depthSampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L26)                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   FogSampler                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L15)                                 | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   MaskSampler                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L17)                                      | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |             NoiseGradSamplerSampler            |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L17)                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                Normals01Sampler                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:321](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L321)                                              | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                SampDetailSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:347](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L347)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                 SampEnvSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:355](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L355)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:381](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L381)                                             | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |               SampParallaxSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:360](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L360)                                           | P+V+VR|                                                                                |
|   s4   |       |           `SamplerComparisonState`           |            SampShadowMapSamplerComp            |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:265](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L265)                                            | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              SampSubsurfaceSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:327](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L327)                                           | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                TintMask4Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L15)                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                   maskSampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L27)                                        | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |              snowSpecAlphaSampler              |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L18)                                      | P+V+VR|                                                                                |
|   s4   |       |                `SamplerState`                |                waterMaskSampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L18)                                        | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                DirDiffuseSampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L16)                                 | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |              MotionVectorsSampler              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L18)                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                Normals02Sampler                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:322](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L322)                                              | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampEnvMaskSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:356](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L356)                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                SampRMAOSSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:363](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L363)                                           | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |               SampStencilSampler               |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:266](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L266)                                            | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                TintMask5Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L16)                                        | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                  alphaSampler                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L28)                                        | P+V+VR|                                                                                |
|   s5   |       |                `SamplerState`                |                shadowMaskSampler               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L19)                                      | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |               DirSpecularSampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L17)                                 | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                Normals03Sampler                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:323](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L323)                                              | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |              PreviousDepthSampler              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L19)                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                SSRSourceSampler                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L20)                                      | P+V+VR|                                                                                |
|   s6   |       |           `SamplerComparisonState`           |          SampFocusShadowMapSamplerComp         |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:267](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L267)                                            | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                 SampGlowSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:366](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L366)                                           | P+V+VR|                                                                                |
|   s6   |       |                `SamplerState`                |                TintMask6Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L17)                                        | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                  DepthSampler                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:324](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L324)                                              | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |              SampGrayscaleSampler              |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:268](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L268)                                            | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                ShadowMaskSampler               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L18)                                 | P+V+VR|                                                                                |
|   s7   |       |                `SamplerState`                |                TintMask7Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L18)                                        | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                 FlowMapSampler                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:325](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L325)                                              | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                SampLayerSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:369](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L369)                                           | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |              SampProjNormalSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:371](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L371)                                           | P+V+VR|                                                                                |
|   s8   |       |                `SamplerState`                |                TintMask8Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L19)                                        | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              FlowMapNormalsSampler             |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:326](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L326)                                              | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |              SampBackLightSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:374](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L374)                                           | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                SampColorSampler                |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:134](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L134)                                     | P+V+VR|                                                                                |
|   s9   |       |                `SamplerState`                |                TintMask9Sampler                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L20)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    AlbedoTex                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L20)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     BaseTex                    |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl#L1)                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |              BlurredShadowTexture              |                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L4)                      | P+V+VR|                                                                                |
|   t0   |       |     `StructuredBuffer<BoundingBoxPacked>`    |             CollisionBoundingBoxes             |                    [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L26)                    | P+V+VR|           [Unmatched](#hlsl-boundingboxpacked-collisionupdatecshlsl)           |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |             [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L3)             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L3)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L21)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOCameraZ.hlsl#L14)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L18)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L14)                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LensFlare.hlsl#L36)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L23)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  DepthTexture                  |                        [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceShadows/RaymarchCS.hlsl#L9)                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 DisplaceMapTex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L64)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                DisplaySamplerTex               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L66)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |             DownScaledBlurredHDRTex            |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L16)                                       | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                EnvCaptureTexture               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L4)                       | P+V+VR|                                                                                |
|   t0   |       |             `TextureCube<float4>`            |                   EnvTexture                   |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L6)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   FlowmapTex                   |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterFlow.hlsl#L13)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 HeightMap01Tex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L61)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  HeightMapTex                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L68)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L16)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCopy.hlsl#L18)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L19)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L23)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLocalMap.hlsl#L14)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRadialBlur.hlsl#L14)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    ImageTex                    |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L15)                                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L3)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   InVLTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L3)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L6)                       | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                        [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurComposite.hlsl#L11)                        | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurHorizontal.hlsl#L11)                       | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  InputTexture                  |                         [skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Menu/BackgroundBlurVertical.hlsl#L11)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                  InputTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/CopyDepthToSharedBufferPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/CopyDepthToSharedBufferPS.hlsl#L5)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                  InputTexture                  |                       [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl#L5)                       | P+V+VR|                                                                                |
|   t0   |       |                   `Buffer`                   |                    Instances                   |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L61)                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                 LightScattering                |      [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L1)      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   NoiseMapTex                  |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISNoise.hlsl#L41)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    NormalTex                   |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L19)                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   OriginalTex                  |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISExp.hlsl#L13)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   RaysTexture                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/SunRaysPS.hlsl#L16)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  ReflectionTex                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:330](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L330)                                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                RefractionNormals               |                  [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L18)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L16)                                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SceneTex                    |                              [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L10)                              | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Source                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L32)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBasicCopy.hlsl#L13)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    SourceTex                   |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L17)                                        | P+V+VR|                                                                                |
|   t0   |       |                  `Texture2D`                 |                  SourceTexture                 |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/CopyPS.hlsl#L1)                                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  SourceTexture                 |                               [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/DownsamplePS.hlsl#L1)                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    SpdSource                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L45)                          | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                 SpecularTexture                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L10)                                 | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L15)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISMap.hlsl#L13)                                               | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                     Src0Tex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L17)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float2>`             |                     TAAMask                    |                           [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L9)                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:383](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L383)                                             | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:330](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L330)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:176](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L176)                                                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexBaseSampler                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:270](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L270)                                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TexBloodColor                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:58](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L58)                                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 TexColorSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:440](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L440)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   TexDiffuse                   |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:97](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L97)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                    TexHeight                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L1)                       | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                TexSourceTexture                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:226](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L226)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                  TintMask0Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L28)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 UnderwaterMask                 |                   [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/UnderwaterMaskUpscalePS.hlsl#L17)                   | P+V+VR|                                                                                |
|   t0   |       |              `Texture3D<float4>`             |                    VBufferA                    |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L3)  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                   VLSourceTex                  |              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L17)              | P+V+VR|                                                                                |
|   t0   |       |        `StructuredBuffer<ClusterAABB>`       |                    clusters                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L14)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                 currentFrameTex                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L16)                                        | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    depthTex                    |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L17)                                           | P+V+VR|                                                                                |
|   t0   |       |                 `TextureCube`                |                  inputTexture                  |                [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L20)                | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                snowAlphaSpecTex                |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L14)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOBlur.hlsl#L14)                                           | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L22)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOMinify.hlsl#L14)                                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L15)                                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISUpsampleDynamicResolution.hlsl#L13)                         | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |                    sourceTex                   |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L20)                                        | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L11)                               | P+V+VR|                                                                                |
|   t0   |       |               `Texture2D<half>`              |                    srcDepth                    |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L6)                            | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<half4>`              |                   srcDiffuse                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L7)                      | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                   srcNDCDepth                  |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L18)                    | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterNormal.cs.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterNormal.cs.hlsl#L4)                     | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L18)                  | P+V+VR|                                                                                |
|   t0   |       |              `Texture2D<float>`              |                 srcWorkingDepth                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L36)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AdaptTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L25)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    AvgLumTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISBlur.hlsl#L17)                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    BlendTex                    |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L27)                                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   BlurredTex                   |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L20)                                      | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |               CollisionInstances               |                    [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L28)                    | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    ColorTex                    |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L20)                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ColorTexture                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L24)                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWorldMap.hlsl#L16)                                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                    DepthTex                    |                  [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/DepthRefractionUpscalePS.hlsl#L19)                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L4)                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |                  DepthTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L4)                          | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  DepthTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L4)                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   DiffuseTex                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L21)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 HeightMap02Tex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterDisplacement.hlsl#L62)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 IndLightingTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSILComposite.hlsl#L16)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   LFSourceTex                  |              [skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISCompositeLensFlareVolumetricLighting.hlsl#L18)              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |               LinearDepthTexture               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L7)                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                NormalsWaterMask                |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L10)                          | P+V+VR|                                                                                |
|   t1   |       |          `StructuredBuffer<float4>`          |                     Origins                    |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:62](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L62)                   | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |             PreviousFrameSourceTex             |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L18)                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                PreviousFrameTex                |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L22)                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                    RampsTex                    |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L17)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float>`              |              RaymarchDepthTexture              |                      [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ApplyVolumetricRaysPS.hlsl#L5)                      | P+V+VR|                                                                                |
|   t1   |       |             `TextureCube<float4>`            |               ReflectionsTexture               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L5)                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  RefractionTex                 |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:331](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L331)                                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L23)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  ShadowMapTex                  |                                [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLighting.hlsl#L15)                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDoubleVision.hlsl#L16)                                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                     Src1Tex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISRefraction.hlsl#L18)                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 TexBlendSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:177](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L177)                                                | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TexBloodAlpha                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:59](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L59)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               TexGrayscaleTexture              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:228](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L228)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexLandColor2Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:401](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L401)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:384](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L384)                                             | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:441](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L441)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:271](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L271)                                            | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:331](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L331)                                           | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  TintMask1Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L29)                                        | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                      UITex                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L11)                              | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                  WaterMaskTex                  |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L17)                                  | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                   historyTex                   |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L17)                                        | P+V+VR|                                                                                |
|   t1   |       |           `StructuredBuffer<Light>`          |                     lights                     |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L15)                      | P+V+VR|                      [Unmatched](#hlsl-light-commonhlsli)                      |
|   t1   |       |              `Texture2D<float4>`             |                    sceneTex                    |                                         [skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDebugSnow.hlsl#L15)                                         | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 snowDiffuseTex                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L18)                                           | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                      srcAo                     |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L7)                            | P+V+VR|                                                                                |
|   t1   |       |               `Texture2D<half>`              |                  srcCurrDepth                  |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L8)                      | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<half4>`              |               srcNormalRoughness               |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L12)                               | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |               srcNormalRoughness               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L37)                                 | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<uint4>`              |                 uintStencilTex                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSimpleColor.hlsl#L19)                                       | P+V+VR|                                                                                |
|   t1   |       |              `Texture2D<float4>`             |                 waterHistoryTex                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L21)                                        | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                SSRReflectionTex                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:340](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L340)                                              | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  SsgiAoTexture                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L42)                                 | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |              TexLandNormal4Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:409](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L409)                                           | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TexProjDetail                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:478](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L478)                                           | P+V+VR|                                                                                |
|   t10  |       |              `Texture2D<float4>`             |                  TintMask10Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L38)                                        | P+V+VR|                                                                                |
|  t100  |       |              `Texture2D<float4>`             |                    Collision                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/GrassCollision.hlsli#L3)                       | P+V+VR|                                                                                |
|  t102  |       |      `StructuredBuffer<LocalShadowData>`     |                  LocalShadows                  |                        [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L36)                        | P+V+VR|              [Unmatched](#hlsl-localshadowdata-lightlimitfixhlsli)             |
|  t105  |       |         `StructuredBuffer<QuadData>`         |                      Quad                      |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L26)                              | P+V+VR|                 [Unmatched](#hlsl-quaddata-landscapeseamshlsli)                |
|  t106  |       |              `Texture2D<float4>`             |                     Color0                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L28)                              | P+V+VR|                                                                                |
|  t107  |       |              `Texture2D<float4>`             |                     Normal0                    |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L29)                              | P+V+VR|                                                                                |
|  t108  |       |              `Texture2D<float4>`             |                     Rmaos0                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L30)                              | P+V+VR|                                                                                |
|  t109  |       |              `Texture2D<float4>`             |                     Color1                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L32)                              | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |               RawSSRReflectionTex              |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:341](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L341)                                              | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  SsgiYTexture                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L43)                                 | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |        TexCharacterLightProjNoiseSampler       |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:481](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L481)                                           | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |              TexLandNormal5Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:410](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L410)                                           | P+V+VR|                                                                                |
|   t11  |       |              `Texture2D<float4>`             |                  TintMask11Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L39)                                        | P+V+VR|                                                                                |
|  t110  |       |              `Texture2D<float4>`             |                     Normal1                    |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L33)                              | P+V+VR|                                                                                |
|  t111  |       |              `Texture2D<float4>`             |                     Rmaos1                     |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LandscapeSeams.hlsli#L34)                              | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                 SsgiCoCgTexture                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L44)                                 | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |              TexLandNormal6Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:411](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L411)                                           | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |      TexRimSoftLightWorldMapOverlaySampler     |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:482](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L482)                                           | P+V+VR|                                                                                |
|   t12  |       |              `Texture2D<float4>`             |                  TintMask12Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L40)                                        | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |               SsgiSpecularTexture              |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:45](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L45)                                 | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |             TexLandLodBlend1Sampler            |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:491](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L491)                                           | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |          TexWorldMapOverlaySnowSampler         |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:485](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L485)                                           | P+V+VR|                                                                                |
|   t13  |       |              `Texture2D<float4>`             |                  TintMask13Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L41)                                        | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |              TexShadowMaskSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:497](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L497)                                           | P+V+VR|                                                                                |
|   t14  |       |              `Texture2D<float4>`             |                  TintMask14Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L42)                                        | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |             TexLandLodBlend2Sampler            |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:492](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L492)                                           | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |             TexLandLodNoiseSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:494](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L494)                                           | P+V+VR|                                                                                |
|   t15  |       |              `Texture2D<float4>`             |                  TintMask15Tex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L43)                                        | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float4>`             |                  DepthTexture                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:507](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L507)                                 | P+V+VR|                                                                                |
|   t17  |       |              `Texture2D<float>`              |                 TexDepthSampler                |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:215](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L215)                                                | P+V+VR|                                                                                |
|   t18  |       |              `Texture2D<float2>`             |                 SharedShadowMap                |                 [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/VolumetricShadows.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/VolumetricShadows.hlsli#L9)                 | P+V+VR|                                                                                |
|   t19  |       |              `Texture3D<float4>`             |  ExponentialHeightFogIntegratedLightScattering |          [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli#L17)          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                     AvgTex                     |                                               [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L29)                                               | P+V+VR|                                                                                |
|   t2   |       |             `TextureCube<float4>`            |                 DefaultCubemap                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/InferCubemapCS.hlsl#L6)                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                    DepthTex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L21)                                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    DepthTex                    |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L21)                             | P+V+VR|                                                                                |
|   t2   |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L16)                          | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-updateprobescshlsl)        |
|   t2   |       |              `Texture2D<float4>`             |                 DisplacementTex                |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:332](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L332)                                              | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float>`              |                       HiZ                      |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:64](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L64)                   | P+V+VR|                                                                                |
|   t2   |       |          `StructuredBuffer<float4>`          |                 InstanceExtras                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:94](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L94)                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture1D<float>`              |              InverseRepartitionTex             |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L12)                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |             LightScatteringHistory             |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L5)  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  MainBufferTex                 |                                  [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyReflections.hlsl#L18)                                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   MaskTexture                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L5)                  | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    MasksTex                    |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISIBLensFlare.hlsl#L18)                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float2>`             |                MotionVectorMask                |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L11)                          | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDownsample.hlsl#L19)                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   SpecularTex                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L22)                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |             TexDepthUtilitySampler             |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:272](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L272)                                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TexFlareColor                 |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:60](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L60)                                       | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |              TexLandColor3Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:402](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L402)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexNoiseGradSampler              |                                                [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:178](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L178)                                                | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 TexNoiseSampler                |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L385)                                             | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                TexNormalSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:333](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L333)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |        TexPrecipitationOcclusionTexture        |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:231](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L231)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |               TexSpecularSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:444](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L444)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                  TintMask2Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L30)                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture3D<float4>`             |                      VLTex                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L23)                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                    depthTex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L24)                                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                 motionBufferTex                |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L22)                                        | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                snowAlphaSpecTex                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSnowSSS.hlsl#L19)                                           | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                  srcCurrNormal                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L9)                      | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<half4>`              |                     srcIlY                     |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L8)                            | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float3>`             |                   srcRadiance                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L38)                                 | P+V+VR|                                                                                |
|   t2   |       |              `Texture2D<float4>`             |                   velocityTex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L18)                                        | P+V+VR|                                                                                |
|   t20  |       |              `Texture2D<float4>`             |                Glint2023NoiseMap               |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/Glints2023.hlsli#L7)                            | P+V+VR|                                                                                |
|   t22  |       |              `Texture3D<float4>`             |ExponentialHeightFogIntegratedLightScatteringFar|          [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/ExponentialHeightFog.hlsli#L18)          | P+V+VR|                                                                                |
|   t25  |       |             `TextureCube<float>`             |               CloudShadowsTexture              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli#L8)                           | P+V+VR|                                                                                |
|   t26  |       |             `TextureCube<float>`             |             CloudSelfShadowTexture             |                          [skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/CloudShadows/CloudShadows.hlsli#L11)                          | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |             [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:4](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L4)             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  AlbedoTexture                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L6)                  | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    AlphaTex                    |                             [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L22)                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   AvgDepthTex                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L22)                                      | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |            ConservativeDepthTexture            |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L6)  | P+V+VR|                                                                                |
|   t3   |       |             `TextureCube<float4>`            |                   CubeMapTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:333](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L333)                                              | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float>`              |                    DepthMask                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L12)                          | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float3>`             |                  MasksTexture                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L13)                                 | P+V+VR|                                                                                |
|   t3   |       |              `Texture3D<float>`              |                    NoiseTex                    |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L13)                      | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                NormalsSSRMaskTex               |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L25)                                      | P+V+VR|                                                                                |
|   t3   |       |              `Texture1D<float4>`             |                 RepartitionTex                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L24)                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     SAOTex                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L23)                                 | P+V+VR|                                                                                |
|   t3   |       |           `StructuredBuffer<uint2>`          |                   SliceTable                   |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:66](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L66)                   | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexDepthSamplerEffect             |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:386](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L386)                                             | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                   TexFlareHDR                  |                                       [skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl:61](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/BloodSplatter.hlsl#L61)                                       | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexLandColor4Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:403](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L403)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |              TexProjDiffuseSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:452](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L452)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:334](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L334)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 TexTintSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:447](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L447)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                TexUnderwaterMask               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:232](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L232)                                           | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                  TintMask3Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L31)                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                 depthBufferTex                 |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L23)                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                    depthTex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L19)                                        | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half2>`              |                    srcIlCoCg                   |                            [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L9)                            | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<float4>`             |                     srcIlY                     |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L14)                               | P+V+VR|                                                                                |
|   t3   |       |              `Texture2D<half3>`              |                   srcPrevGeo                   |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L10)                     | P+V+VR|                                                                                |
|   t30  |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                    [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L16)                    | P+V+VR|                                                                                |
|   t31  |       |             `TextureCube<float3>`            |                   EnvTexture                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/DynamicCubemaps.hlsli#L17)                    | P+V+VR|                                                                                |
|   t35  |       |           `StructuredBuffer<Light>`          |                     lights                     |                        [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L24)                        | P+V+VR|                                                                                |
|   t36  |       |           `StructuredBuffer<uint>`           |                    lightList                   |                        [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L25)                        | P+V+VR|                                                                                |
|   t37  |       |         `StructuredBuffer<LightGrid>`        |                    lightGrid                   |                        [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/LightLimitFix.hlsli#L26)                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |                  DepthTexture                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L23)                                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     FogTex                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L24)                                 | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     MaskTex                    |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISDepthOfField.hlsl#L23)                                      | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               NoiseGradSamplerTex              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L25)                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  NormalTexture                 |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L7)                  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  Normals01Tex                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:334](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L334)                                              | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float>`              |          PrevConservativeDepthTexture          |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L7)  | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                TexDetailSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:448](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L448)                                           | P+V+VR|                                                                                |
|   t4   |       |             `TextureCube<float4>`            |                  TexEnvSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:456](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L456)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                             [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:387](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L387)                                             | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexLandColor5Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:404](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L404)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |               TexParallaxSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:461](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L461)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |              TexSubsurfaceSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:335](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L335)                                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  TintMask4Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L32)                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                     maskTex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L20)                                        | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                snowSpecAlphaTex                |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L26)                                      | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<half4>`              |                  srcGiSpecular                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L10)                           | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float2>`             |                    srcIlCoCg                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L15)                               | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  srcMotionVec                  |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L11)                     | P+V+VR|                                                                                |
|   t4   |       |              `Texture2D<float4>`             |                  waterMaskTex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISWaterBlend.hlsl#L24)                                        | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  DirDiffuseTex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:25](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L25)                                 | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                MotionVectorsTex                |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L26)                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  Normals02Tex                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:335](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L335)                                              | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float3>`             |               ReflectanceTexture               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L29)                                 | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                TexEnvMaskSampler               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L457)                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |              TexLandColor6Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:405](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L405)                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                 TexRMAOSSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:464](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L464)                                           | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<uint4>`              |                TexStencilSampler               |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:275](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L275)                                            | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  TintMask5Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L33)                                        | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    alphaTex                    |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISTemporalAA.hlsl#L21)                                        | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                  shadowMaskTex                 |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L27)                                      | P+V+VR|                                                                                |
|   t5   |       |              `Texture2D<float4>`             |                    srcPrevY                    |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L41)                                 | P+V+VR|                                                                                |
|   t50  |       |               `Texture3D<sh2>`               |              SkylightingProbeArray             |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L14)                            | P+V+VR|                                                                                |
|   t53  |       |              `Texture3D<float>`              |           ShadowVisibilityProbeArray           |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/Skylighting.hlsli#L18)                            | P+V+VR|                                                                                |
|   t55  |       |              `Texture2D<float4>`             |           TerrainBlendingMaskTexture           |                     [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/TerrainBlending.hlsli:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/TerrainBlending.hlsli#L5)                     | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 DirSpecularTex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L26)                                 | P+V+VR|                                                                                |
|   t6   |       |             `TextureCube<float3>`            |                   EnvTexture                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L30)                                 | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  Normals03Tex                  |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:336](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L336)                                              | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                PreviousDepthTex                |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L27)                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  SSRSourceTex                  |                                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl:28](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISSAOComposite.hlsl#L28)                                      | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                 TexGlowSampler                 |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:467](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L467)                                           | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float4>`             |                  TintMask6Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L34)                                        | P+V+VR|                                                                                |
|   t6   |       |               `Texture2D<half>`              |                    srcPrevAo                   |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L13)                     | P+V+VR|                                                                                |
|   t6   |       |              `Texture2D<float2>`             |                   srcPrevCoCg                  |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L42)                                 | P+V+VR|                                                                                |
|   t60  |       |              `Texture2D<float2>`             |               ShadowHeightTexture              |                       [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/TerrainShadows.hlsli:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/TerrainShadows.hlsli#L3)                       | P+V+VR|                                                                                |
|   t65  |       |              `Texture2D<float4>`             |                  WaterCaustics                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/WaterEffects/WaterCaustics.hlsli:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WaterEffects/WaterCaustics.hlsli#L1)                          | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                    DepthTex                    |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:337](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L337)                                              | P+V+VR|                                                                                |
|   t7   |       |             `TextureCube<float3>`            |              EnvReflectionsTexture             |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L31)                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  ShadowMaskTex                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISLightingComposite.hlsl#L27)                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |               TexGrayscaleSampler              |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:277](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L277)                                            | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                  TintMask7Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:35](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L35)                                        | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<float4>`             |                srcPrevGISpecular               |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L43)                                 | P+V+VR|                                                                                |
|   t7   |       |              `Texture2D<half4>`              |                   srcPrevIlY                   |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L14)                     | P+V+VR|                                                                                |
|   t70  |       |              `Texture2D<float4>`             |               TexPrecipOcclusion               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/WetnessEffects/WetnessEffects.hlsli#L7)                       | P+V+VR|                                                                                |
|   t71  |       |              `Texture2D<float4>`             |               TexSkinExtraSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:500](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L500)                                           | P+V+VR|                                                                                |
|   t72  |       |              `Texture2D<float4>`             |               TexSkinDetailNormal              |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skin/Skin.hlsli#L27)                                          | P+V+VR|                                                                                |
|   t73  |       |              `Texture2D<float>`              |                 TexTangentShift                |                                          [skyrim-community-shaders/build/ALL/aio/Shaders/Hair/Hair.hlsli:11](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Hair/Hair.hlsli#L11)                                          | P+V+VR|                                                                                |
|   t74  |       |              `Texture2D<float4>`             |              TexSkinWetnessSampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:501](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L501)                                           | P+V+VR|                                                                                |
|   t75  |       |              `Texture2D<float4>`             |           TexSkinWetnessNormalSampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:502](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L502)                                           | P+V+VR|                                                                                |
|   t76  |       |               `Texture2D<sh2>`               |                  EnvIBLTexture                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L16)                                            | P+V+VR|                                                                                |
|   t77  |       |               `Texture2D<sh2>`               |                  SkyIBLTexture                 |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L17)                                            | P+V+VR|                                                                                |
|   t78  |       |             `TextureCube<float4>`            |             StaticDiffuseIBLTexture            |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L18)                                            | P+V+VR|                                                                                |
|   t79  |       |             `TextureCube<float4>`            |            StaticSpecularIBLTexture            |                                            [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/IBL.hlsli#L19)                                            | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                   FlowMapTex                   |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L338)                                              | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexLandNormal2Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:407](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L407)                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                 TexLayerSampler                |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:470](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L470)                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |              TexProjNormalSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:472](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L472)                                           | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float4>`             |                  TintMask8Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L36)                                        | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<float2>`             |                    srcNormal                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:44](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L44)                                 | P+V+VR|                                                                                |
|   t8   |       |              `Texture2D<half2>`              |                  srcPrevIlCoCg                 |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L15)                     | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |           TexLandDisplacement0Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:422](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L422)                                           | P+V+VR|                                                                                |
|   t80  |       |              `Texture2D<float4>`             |               TexRaindropNormals               |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:235](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L235)                                           | P+V+VR|                                                                                |
|   t81  |       |              `Texture2D<float4>`             |           TexLandDisplacement1Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:423](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L423)                                           | P+V+VR|                                                                                |
|   t82  |       |              `Texture2D<float4>`             |           TexLandDisplacement2Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:424](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L424)                                           | P+V+VR|                                                                                |
|   t83  |       |              `Texture2D<float4>`             |           TexLandDisplacement3Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L425)                                           | P+V+VR|                                                                                |
|   t84  |       |              `Texture2D<float4>`             |           TexLandDisplacement4Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:426](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L426)                                           | P+V+VR|                                                                                |
|   t85  |       |              `Texture2D<float4>`             |           TexLandDisplacement5Sampler          |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:427](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L427)                                           | P+V+VR|                                                                                |
|   t87  |       |              `Texture2D<float4>`             |              TexLandRMAOS2Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:430](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L430)                                           | P+V+VR|                                                                                |
|   t88  |       |              `Texture2D<float4>`             |              TexLandRMAOS3Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:431](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L431)                                           | P+V+VR|                                                                                |
|   t89  |       |              `Texture2D<float4>`             |              TexLandRMAOS4Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:432](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L432)                                           | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                FlowMapNormalsTex               |                                              [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:339](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L339)                                              | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |               TexBackLightSampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:475](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L475)                                           | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |              TexLandNormal3Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:408](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L408)                                           | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<float4>`             |                  TintMask9Tex                  |                                        [skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISAlphaBlend.hlsl#L37)                                        | P+V+VR|                                                                                |
|   t9   |       |              `Texture2D<half4>`              |                srcPrevGISpecular               |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L16)                     | P+V+VR|                                                                                |
|   t90  |       |              `Texture2D<float4>`             |              TexLandRMAOS5Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:433](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L433)                                           | P+V+VR|                                                                                |
|   t91  |       |              `Texture2D<float4>`             |              TexLandRMAOS6Sampler              |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:434](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L434)                                           | P+V+VR|                                                                                |
|   t92  |       |              `Texture2D<float4>`             |              TexLandTHDisp0Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:413](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L413)                                           | P+V+VR|                                                                                |
|   t93  |       |              `Texture2D<float4>`             |              TexLandTHDisp1Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:414](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L414)                                           | P+V+VR|                                                                                |
|   t94  |       |              `Texture2D<float4>`             |              TexLandTHDisp2Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:415](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L415)                                           | P+V+VR|                                                                                |
|   t95  |       |              `Texture2D<float4>`             |              TexLandTHDisp3Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:416](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L416)                                           | P+V+VR|                                                                                |
|   t96  |       |              `Texture2D<float4>`             |              TexLandTHDisp4Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:417](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L417)                                           | P+V+VR|                                                                                |
|   t97  |       |              `Texture2D<float4>`             |              TexLandTHDisp5Sampler             |                                           [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:418](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L418)                                           | P+V+VR|                                                                                |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            |                              [skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/ShadowSampling.hlsli#L34)                              | P+V+VR|        [Unmatched](#hlsl-directionalshadowlightdata-shadowsamplinghlsli)       |
|   t98  |       |`StructuredBuffer<DirectionalShadowLightData>`|             DirectionalShadowLights            | [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L39) | P+V+VR|[Unmatched](#hlsl-directionalshadowlightdata-volumetricfoglightscatteringcshlsl)|
|   u0   |       |             `RWTexture2D<float>`             |               BlendedDepthTexture              |                           [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/DepthBlend.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainBlending/DepthBlend.hlsl#L1)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    Collision                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassCollision/CollisionUpdateCS.hlsl#L30)                    | P+V+VR|                                                                                |
|   u0   |       |                   `Buffer`                   |                    Compacted                   |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:68](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L68)                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |            ConservativeDepthTexture            |[skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogConservativeDepthCS.hlsl#L3)| P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingGenerateCS.hlsl#L15)                      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float>`             |                    DensityRW                   |                       [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingRaymarchCS.hlsl#L2)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      Dest                      |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/RCAS/RCAS.hlsl#L33)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    HDROutput                   |                              [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/HDROutputCS.hlsl#L12)                              | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                       HiZ                      |                        [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl#L5)                        | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<sh2>`              |                   IBLTexture                   |                                     [skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/IBL/DiffuseIBLCS.hlsl#L7)                                     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |            IntegratedLightScattering           |      [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogIntegrationCS.hlsl#L2)      | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                 LightScattering                |  [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogLightScatteringCS.hlsl#L8)  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                     MainRW                     |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L16)                                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurHCS.hlsl#L7)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutVLTexture                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISVolumetricLightingBlurVCS.hlsl#L7)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    OutputRW                    |             [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/DiffuseExtractionCS.hlsl#L1)             | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  OutputTexture                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/BlurVolumetricRaysCS.hlsl#L8)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                  OutputTexture                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl:8](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effects11/ColorCorrectionCS.hlsl#L8)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                       [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl:6](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/BlurShadowCS.hlsl#L6)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |                  OutputTexture                 |                 [skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/VolumetricShadows/DownsampleShadowCS.hlsl#L3)                 | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float2>`            |               RWTexShadowHeights               |                       [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainShadows/ShadowUpdate.cs.hlsl#L2)                       | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                  ReactiveMask                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L14)                          | P+V+VR|                                                                                |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                     Result                     |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl:2](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/DetectComplexCS.hlsl#L2)                   | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      SSSRW                     |                  [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SeparableSSSCS.hlsl#L1)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                     SpdMip1                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L29)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                      UITex                     |                            [skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl:7](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/HDRDisplay/UIBrightnessCS.hlsl#L7)                            | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture3D<float4>`            |                    VBufferA                    |         [skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogMaterialCS.hlsl:3](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ExponentialHeightFog/VolumetricFogMaterialCS.hlsl#L3)         | P+V+VR|                                                                                |
|   u0   |       |       `RWStructuredBuffer<ClusterAABB>`      |                    clusters                    |                     [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterBuildingCS.hlsl#L27)                     | P+V+VR|                   [Unmatched](#hlsl-clusteraabb-commonhlsli)                   |
|   u0   |       |          `RWStructuredBuffer<uint>`          |                lightIndexCounter               |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L17)                      | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture2D<half>`             |                      outAo                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L12)                           | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float>`             |                    outDepth0                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L20)                    | P+V+VR|                                                                                |
|   u0   |       |              `RWTexture3D<sh2>`              |                  outProbeArray                 |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L18)                          | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                  outRadiance0                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L20)                  | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float3>`            |                outRadianceDisocc               |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L18)                     | P+V+VR|                                                                                |
|   u0   |       |             `RWTexture2D<float4>`            |                    tex\_noise                   |                            [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/noisegen.cs.hlsl:1](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Glints/noisegen.cs.hlsl#L1)                            | P+V+VR|                                                                                |
|   u1   |       |         `RWStructuredBuffer<float4>`         |                     Extras                     |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:69](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L69)                   | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |           NormalTAAMaskSpecularMaskRW          |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:17](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L17)                                 | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                     SpdMip2                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:30](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L30)                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |           TransparencyCompositionMask          |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L15)                          | P+V+VR|                                                                                |
|   u1   |       |          `RWStructuredBuffer<uint>`          |                 lightIndexList                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L18)                      | P+V+VR|                                                                                |
|   u1   |       |              `RWTexture3D<uint>`             |               outAccumFramesArray              |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L19)                          | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float>`             |                    outDepth1                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L21)                    | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                     outIlY                     |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L18)                               | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<half4>`             |                     outIlY                     |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L13)                           | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float3>`            |                  outRadiance1                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L21)                  | P+V+VR|                                                                                |
|   u1   |       |             `RWTexture2D<float4>`            |                      outY                      |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L47)                                 | P+V+VR|                                                                                |
|   u10  |       |             `RWTexture2D<float>`             |                    SpdMip11                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L40)                          | P+V+VR|                                                                                |
|   u11  |       |             `RWTexture2D<float>`             |                    SpdMip12                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:41](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L41)                          | P+V+VR|                                                                                |
|   u12  |       |                   `Buffer`                   |                   SpdCounter                   |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L42)                          | P+V+VR|                                                                                |
|   u2   |       |                   `Buffer`                   |                     Counter                    |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:70](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L70)                   | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |               MotionVectorOutput               |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:16](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L16)                          | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                 MotionVectorsRW                |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DeferredCompositeCS.hlsl#L18)                                 | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                     SpdMip3                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L31)                          | P+V+VR|                                                                                |
|   u2   |       |        `RWStructuredBuffer<LightGrid>`       |                    lightGrid                   |                      [skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/LightLimitFix/ClusterCullingCS.hlsl#L19)                      | P+V+VR|                    [Unmatched](#hlsl-lightgrid-commonhlsli)                    |
|   u2   |       |             `RWTexture2D<float2>`            |                     outCoCg                    |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:48](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L48)                                 | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                    outDepth2                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L22)                    | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float2>`            |                    outIlCoCg                   |                               [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl:19](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/blur.cs.hlsl#L19)                               | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<half2>`             |                    outIlCoCg                   |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:14](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L14)                           | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float3>`            |                  outRadiance2                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L22)                  | P+V+VR|                                                                                |
|   u2   |       |             `RWTexture2D<float>`             |                  outRemappedAo                 |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L20)                     | P+V+VR|                                                                                |
|   u2   |       |              `RWTexture3D<uint>`             |                outShadowBitmask                |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:20](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L20)                          | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                   DepthOutput                  |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl:18](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Upscaling/EncodeTexturesCS.hlsl#L18)                          | P+V+VR|                                                                                |
|   u3   |       |  `RWStructuredBuffer<CaptureLightingState>`  |                  LightingState                 |                      [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L21)                      | P+V+VR|           [Unmatched](#hlsl-capturelightingstate-capturecommonhlsli)           |
|   u3   |       |                   `Buffer`                   |                 MidLODCompacted                |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:72](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L72)                   | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                     SpdMip4                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:32](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L32)                          | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float>`             |                    outDepth3                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L23)                    | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                  outGISpecular                 |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L49)                                 | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<half4>`             |                  outGiSpecular                 |                           [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/upsample.cs.hlsl#L15)                           | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float3>`            |                  outRadiance3                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L23)                  | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture2D<float4>`            |                 outRemappedIlY                 |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L21)                     | P+V+VR|                                                                                |
|   u3   |       |             `RWTexture3D<float>`             |               outShadowVisibility              |                          [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:21](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L21)                          | P+V+VR|                                                                                |
|   u4   |       |         `RWStructuredBuffer<float4>`         |                  MidLODExtras                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:73](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L73)                   | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                     SpdMip5                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L33)                          | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float>`             |                    outDepth4                   |                    [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterDepths.cs.hlsl#L24)                    | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<half3>`             |                   outPrevGeo                   |                                 [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/gi.cs.hlsl#L50)                                 | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float3>`            |                  outRadiance4                  |                  [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/prefilterRadiance.cs.hlsl#L24)                  | P+V+VR|                                                                                |
|   u4   |       |             `RWTexture2D<float2>`            |                outRemappedIlCoCg               |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:22](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L22)                     | P+V+VR|                                                                                |
|   u5   |       |                   `Buffer`                   |                 FarLODCompacted                |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:75](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L75)                   | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float>`             |                     SpdMip6                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L34)                          | P+V+VR|                                                                                |
|   u5   |       |             `RWTexture2D<float4>`            |            outRemappedPrevGISpecular           |                     [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl:23](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/radianceDisocc.cs.hlsl#L23)                     | P+V+VR|                                                                                |
|   u6   |       |         `RWStructuredBuffer<float4>`         |                  FarLODExtras                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:76](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L76)                   | P+V+VR|                                                                                |
|   u6   |       |             `RWTexture2D<float>`             |                     SpdMip7                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:36](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L36)                          | P+V+VR|                                                                                |
|   u7   |       |                   `Buffer`                   |                   LODCounters                  |                   [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:78](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L78)                   | P+V+VR|                                                                                |
|   u7   |       |             `RWTexture2D<float>`             |                     SpdMip8                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:37](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L37)                          | P+V+VR|                                                                                |
|   u8   |       |             `RWTexture2D<float>`             |                     SpdMip9                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L38)                          | P+V+VR|                                                                                |
|   u9   |       |             `RWTexture2D<float>`             |                    SpdMip10                    |                          [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:39](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L39)                          | P+V+VR|                                                                                |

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:111](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L111)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:43](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L43)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:99](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L99)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (DistantTree.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl:104](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DistantTree.hlsl#L104)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:95](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L95)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerTechnique` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:425](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L425)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:432](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L432)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:439](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L439)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `IndexedTexcoordBuffer` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:131](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L131)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Effect.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl:420](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Effect.hlsl#L420)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl:29](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISApplyVolumetricLighting.hlsl#L29)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl:31](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISHDR.hlsl#L31)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl:24](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ISReflectionsRayTracing.hlsl#L24)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:505](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L505)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerMaterial` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:512](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L512)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 24
*   Status: Unmatched

***

## HLSL `PerGeometry` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:558](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L558)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 16
*   Status: Unmatched

***

## HLSL `VS_PerFrame` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:122](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L122)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefBuffer` (Lighting.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl:578](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Lighting.hlsl#L578)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Particle.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L38)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerGeometry` (Particle.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:238](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L238)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L67)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 15
*   Status: Unmatched

***

## HLSL `cb7` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:96](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L96)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `cb8` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:101](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L101)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrame` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:338](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L338)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:345](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L345)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerMaterial` (RunGrass.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl:385](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/RunGrass.hlsl#L385)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `PerGeometry` (Sky.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:180](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L180)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Sky.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl:185](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Sky.hlsl#L185)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:279](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L279)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerMaterial` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:288](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L288)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `PerGeometry` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:294](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L294)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `AlphaTestRefCB` (Utility.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl:308](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Utility.hlsl#L308)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerTechnique` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:343](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L343)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `PerMaterial` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:352](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L352)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 14
*   Status: Unmatched

***

## HLSL `PerGeometry` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:370](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L370)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `LLPerGeometry` (Color.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Color.hlsli:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Color.hlsli#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli:97](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/Permutation.hlsli#L97)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

***

## HLSL `SharedData` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L9)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 24
*   Status: Unmatched

## Composite Buffer: FeatureData

### HLSL `GrassLightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:38](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L38)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 8
*   Status: Unmatched

### HLSL `CPMSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:52](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L52)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 6
*   Status: Unmatched

### HLSL `CubemapCreatorSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:63](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L63)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `TerraOccSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:71](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L71)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 5
*   Status: Unmatched

### HLSL `LightLimitFixSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:81](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L81)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `WetnessEffectsSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:93](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L93)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 32
*   Status: Unmatched

### HLSL `SkylightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:138](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L138)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `CloudShadowsSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:152](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L152)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `LODBlendingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:158](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L158)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `HairSpecularSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:170](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L170)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 17
*   Status: Unmatched

### HLSL `TerrainVariationSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:193](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L193)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

### HLSL `IBLSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:200](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L200)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 10
*   Status: Unmatched

### HLSL `ExtendedTranslucencySettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:216](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L216)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

### HLSL `LinearLightingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:224](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L224)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 27
*   Status: Unmatched

### HLSL `ENBSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:256](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L256)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 101
*   Status: Unmatched

### HLSL `TerrainBlendingSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:393](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L393)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `ExponentialHeightFogSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:399](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L399)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 44
*   Status: Unmatched

### HLSL `TruePBRSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:449](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L449)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

### HLSL `SkinData` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:457](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L457)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 7
*   Status: Unmatched

### HLSL `HorizonFixSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:468](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L468)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 1
*   Status: Unmatched

### HLSL `RainRefractionSettings` (SharedData.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli:474](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/SharedData.hlsli#L474)

**No matching C++ struct found**

#### Summary:

*   Total HLSL Fields: 3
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

## HLSL `BC6HEncodeCB` (BC6HEncodeCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl:49](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/BC6HEncodeCS.hlsl#L49)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `UpdateData` (CaptureCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:27](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L27)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `SpecularMapFilterSettings` (SpecularIrradianceCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl:15](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/SpecularIrradianceCS.hlsl#L15)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 1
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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:5](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L5)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 25
*   Status: Unmatched

***

## HLSL `CullBucket` (GrassCullingCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl:42](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassCullingCS.hlsl#L42)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 13
*   Status: Unmatched

***

## HLSL `HiZParams` (GrassHiZCS.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl:10](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/GrassHiZCS.hlsl#L10)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `SpdParams` (SPD.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl:47](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/GrassOptimizations/SPD/SPD.hlsl#L47)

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

*   Total HLSL Fields: 2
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

## HLSL `SSGICB` (common.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/ScreenSpaceGI/common.hlsli#L26)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 27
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

*   Total HLSL Fields: 1
*   Status: Unmatched

***

## HLSL `PerFrameSSS` (SSSCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli:12](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/SubsurfaceScattering/SSSCommon.hlsli#L12)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl:270](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Particle.hlsl#L270)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 4
*   Status: Unmatched

***

## HLSL `FlowmapData` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:408](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L408)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `WaterNormalData` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:622](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L622)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `DiffuseOutput` (Water.hlsl)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl:893](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Water.hlsl#L893)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 5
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

*   Total HLSL Fields: 12
*   Status: Unmatched

***

## HLSL `IndirectContext` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:33](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L33)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `DirectLightingOutput` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:40](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L40)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 3
*   Status: Unmatched

***

## HLSL `IndirectLobeWeights` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:50](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L50)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched

***

## HLSL `MaterialProperties` (LightingCommon.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli:67](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Common/LightingCommon.hlsli#L67)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 32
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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl:9](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/Skylighting/UpdateProbesCS.hlsl#L9)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli:13](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/DynamicCubemaps/CaptureCommon.hlsli#L13)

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

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli:26](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli#L26)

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

## HLSL `StochasticCorner` (TerrainVariation.hlsli)

**HLSL File:** [skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli:34](https://github.com/doodlum/skyrim-community-shaders/blob/dev/skyrim-community-shaders/build/ALL/aio/Shaders/TerrainVariation/TerrainVariation.hlsli#L34)

**No matching C++ struct found**

### Summary:

*   Total HLSL Fields: 2
*   Status: Unmatched
