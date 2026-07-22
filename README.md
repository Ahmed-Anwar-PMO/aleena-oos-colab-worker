# Aleena OOS Colab GPU Worker

Open the notebook in Google Colab, confirm the runtime is using a T4 GPU, run all cells, and leave the final worker cell running:

https://colab.research.google.com/github/Ahmed-Anwar-PMO/aleena-oos-colab-worker/blob/main/Aleena_OOS_GPU_Worker.ipynb

The first cell stores `credentials.json` once at `MyDrive/Aleena OOS/credentials.json` and restores it into each temporary Colab runtime. The worker uses it to publish a versioned CUDA heartbeat in `_OOS_System`, prioritizes `pending_local` jobs in `_OOS_Colab_Image_Queue`, indexes every Shopify gallery image, returns up to 100 FashionSigLIP product candidates, and writes the ranked results back to the queue.

Restart and run all notebook cells after a worker release. The local app rejects an outdated heartbeat so it cannot silently reuse the old featured-image-only catalog index.

No API keys or service-account credentials are stored in this repository, release, or payload.
