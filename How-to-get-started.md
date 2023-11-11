This page is dedicated for recording How I setup the environment. As I have previous mentioned, microsoft is clumsy and messy in managing their hardware and therefore the whole getting started is confusing and time-consuming. I will help nerdy microsoft engineer to figure out how to setup many of the content so you are welcome microsoft

-- Macrohard

# MRTK
MRTK is used for developing Hololens App "With ease". However, due to the incompetance of microsoft, sometimes the ease is not at all relieved. I would still recommend MRTK if you are a new developer as it offers a lot of useful feature, but bear in mind it is developed by microsoft, and for all the thing we know about it, it is not at all good at writing perfect code and bug can happens a lot
## Version Selection
By the time the writer write this blog, MRTK 3 crashes on my Hololens so I cannot really test it. However, the development with MRTK 3 seems confusing to me since there are no integrated system anymore. Instead, it is using many of the subsystem that can assemble together. This seems to be elegant but how microsoft handles the subsystem completely ruined them. Therefore, I would recommend MRTK 2 (Plus we all know that microsoft develop their product at a good-shit cycle. That is, Winxp good - Vista shit - Win7 good - Win8 shit - Win10 good - Win11 shit). Another reason is that most of the tutorial by 11/11 is still in terms of MRTK2 unless the one provided by microsoft - It seems to be MRTK3 beta version, not MRTK 3 official, and who uses beta version to make tutorial? right microsoft
# Research Mode
The official Hololens2ForCV repo is really nice for its info. But as for the document? It would be a shame for shit if it is compared with the document. I would recommend Peter Gu's Hololens 2 Research Mode Unity Plugin which is far more integrated (Believe me, you would not want to work with C++ and write tedious code dealing with microsoft API that is as confusing as the company itself)
## Changes made to plugin
Peter's plugin is awesome, way better than microsoft's official repository. However, I have made modification to make it more suitable for my task.
### Point Cloud Region of Interest
In capturing point cloud, the Hololens 2 research mode unity plugin uses ROI to reduce the point cloud size. However, I do not need it so I uncommented it
### RGBPV Camera
Integrating Hololens2ForCV's example stream recorder and the plugin I have added the capture of RGBPV Camera function in addition to the LF/RF sensor and depth sensor
# Spatial Anchor
This thing is used to locate two different Hololens device
This is the most confusing part and choosing Azure Spatial Anchor is definitely one of the worst decision I made. The document microsoft provide is conflicting, useless, and confusing. A better solution would be using unity's native AR Anchor and its sharing function (UnityEngine.XR.ARFoundation.ARAnchor)
## Get started best practice
If you insist on Azure Spatial Anchor because you are stubborn like me, proceed with downloading [Microsoft's Azure Spatial Anchor Sample](https://github.com/microsoft/MixedRealityLearning/releases) and uses its anchor module script as a starting point. It reduces a lot of work and many function can be directly called. **DON'T READ THE DOCUMENTATION. IT IS USELESS**