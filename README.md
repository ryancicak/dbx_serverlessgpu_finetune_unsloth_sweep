# Sweep Llama 3.2-3B Finetuning with Unsloth (Using Serverless GPU)
Efficient end-to-end workflow to finetune Llama-3.x models (1B/3B) using Unsloth on Databricks Serverless GPU, with integrated MLflow checkpointing and streamlined model serving for inference.

In this Notebook within Databricks, we'll do the following:
- Pulling models unsloth/Llama-3.2-1B-Instruct or unsloth/Llama-3.2-3B-Instruct from Hugging Face.
- Use GPU Serverless for this notebook! (a10)
- Each cell's purpose is indicated at the top.
- Shoutout to Xiaohan Zhang for doing all the heavy lifting with Unsloth sweeps in this notebook! You crawled/walked so the rest of us could run!

##### Admins have Serverless Network policies turned on "Restricted access to specific destinations"?
###### Add the following to your Network policies > Egress rules
- Allowed domains (Install Dependencies [pip]): pypi.org, files.pythonhosted.org, python.org
- Allowed domains (Pulling Models [Hugging Face]): huggingface.co, cdn-lfs.huggingface.co, transfer.xethub.hf.co, cas-server.xethub.hf.co, raw.githubusercontent.com
- Allowed domains (Model Serving [Anaconda]): conda.anaconda.org, repo.anaconda.com
