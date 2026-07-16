# Aleena OOS Colab GPU Worker

Open the notebook in Google Colab, confirm the runtime is using a T4 GPU, run all cells, and leave the final worker cell running:

https://colab.research.google.com/github/Ahmed-Anwar-PMO/aleena-oos-colab-worker/blob/main/Aleena_OOS_GPU_Worker.ipynb

The first cell uploads the local `credentials.json` directly into the temporary Colab runtime. The worker uses it to publish a CUDA heartbeat in `_OOS_System`, prioritizes `pending_local` jobs in `_OOS_Colab_Image_Queue`, runs FashionSigLIP on the Colab GPU, and writes ranked Shopify candidates back to the queue.

No API keys or service-account credentials are stored in this repository, release, or payload.
