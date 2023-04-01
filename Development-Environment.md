1. Install [[AUTOMATIC1111](https://github.com/AUTOMATIC1111)
/
[stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)] As instructed.
2. Set your Python interpreter to `<stable-diffsion-webui-path>/venv/python3`.
3. I prefer not develop directly in `stable-diffusion-webui/extension`, so I had to:
* set `PYTHONPATH` to `<prefix>/stable-diffusion-webui:<prefix>/stable-diffusion-webui/repositories/stable-diffusion-stability-ai:<prefix>/stable-diffusion-webui/repositories/taming-transformers:<prefix>/stable-diffusion-webui/repositories/CodeFormer:<prefix>/stable-diffusion-webui/repositories/BLIP:<prefix>/stable-diffusion-webui/repositories/k-diffusion`
* I am using PyCharm, to make the IDE aware of and able to import the code in stable-diffusion-webui's main repository, add the `stable-difussion-webui` directory to content root under `settings/project: sd-webui-Quickr/add content root`.