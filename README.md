Enhanced 3D U-Net for BraTS Local Synthesis

This repository contains the notebook used for our BraTS-Inpainting 2026 submission, Enhanced 3D U-Net for BraTS Local Synthesis: Attention, Deep Supervision, and Edge-Aware Inpainting.

Overview

The implementation is a 3D U-Net-based MRI inpainting framework with:

Attention-gated skip connections

Residual convolutional blocks

Deep supervision

Edge-aware 3D Sobel gradient loss

Hybrid random-masking augmentation

FP16 mixed-precision training

Sliding-window inference

The main implementation is provided in the kaggle notebook:


Execution Environment

Training and inference were performed on Kaggle because the complete training workload exceeded the available continuous GPU/session time.

Recorded environment:

GPU: NVIDIA Tesla T4

Available VRAM: approximately 15.6 GB

Mixed precision: FP16

Batch size: 1

Training patch size: 128 × 128 × 96

Training subjects: 1,125

Local validation subjects: 126

Submission/inference subjects: 219

Trainable parameters: 6,150,943

Training Configuration

Optimizer: Adam

Initial learning rate: 1e-4

Betas: (0.9, 0.999)

Weight decay: 1e-5

Scheduler: Cosine Annealing Warm Restarts

Initial restart period: 50 epochs

Restart multiplier: 2

Minimum learning rate: 1e-6

Training target: 300 epochs

Batch size: 1

Patch size: 128 × 128 × 96

Mixed precision: FP16

Gradient clipping: maximum norm 1.0

Two training patches were sampled per subject per epoch.

Training Under Kaggle Session Constraints

The complete 300-epoch training run was performed through multiple Kaggle sessions because of GPU/session-duration constraints.

To avoid losing progress, checkpoints were saved/exported at 15-epoch intervals. Each new Kaggle session loaded the latest checkpoint and resumed training from the corresponding epoch instead of restarting from epoch 1.

The workflow was:

Start training.

Train until the available Kaggle session ends or the next checkpoint interval is reached.

Save the model checkpoint and training state.

Download/export the checkpoint.

Start a new Kaggle session.

Load the previous checkpoint.

Restore the model, optimizer, scheduler and mixed-precision scaler states.

Continue from the saved epoch.

Repeat until epoch 300.

Use the final checkpoint for validation and inference.

This allowed the complete 300-epoch experiment to be completed despite Kaggle session limitations.

Checkpoints

The checkpoint-resume procedure preserves the training state, including:

Model weights

Optimizer state

Learning-rate scheduler state

Mixed-precision scaler state

Epoch information

Best validation information where applicable

The final evaluation used:

epoch0300_ssim0.9065.pt

The recorded run successfully restored the scheduler and scaler states before using the epoch-300 checkpoint.

The highest validation SSIM observed in the training history was approximately 0.9075 at epoch 295; the reported final evaluation uses the epoch-300 checkpoint.

Validation

The notebook evaluates:

MSE

PSNR

SSIM

The metrics are computed over the healthy-tissue evaluation region. SSIM uses the healthy-mask bounding box to preserve the spatial context required by the windowed calculation.

Final local validation results for 126 subjects:

Metric

Mean

Standard Deviation

MSE

0.00297211

0.00271832

PSNR

27.6247778 dB

5.3161319 dB

SSIM

0.90645168

0.04971656

The notebook also saves per-case validation results and a CSV summary.

Inference

Because the full MRI volume is larger than the training patch, reconstruction uses sliding-window inference with overlapping patches and blending.

The inference workflow:

Load the trained checkpoint.

Load the MRI volume and required mask information.

Extract 3D patches.

Run the model on each patch.

Blend overlapping predictions.

Reconstruct the complete volume.

Save the output as NIfTI.

The final inference run generated predictions for 219 submission subjects.

Example output filename:

BraTS-GLI-00001-000-t1n-inference.nii.gz

Reproducing the Experiment

The main implementation is provided in:

brats-inpainting-updated-bbox-ssim (1).ipynb

The notebook contains the complete workflow for:

Dataset preparation

Dataset visualization

Model construction

Loss functions

Training

Checkpoint saving and loading

Checkpoint-based training resumption

Validation

MSE, PSNR and SSIM calculation

Sliding-window inference

Result generation

Before running the notebook, configure the dataset and checkpoint paths for the target environment.

The BraTS dataset is not redistributed in this repository. Users must obtain the dataset through the appropriate data-access procedure.

Training

Training can be started from the initial configuration or resumed from a previously saved checkpoint.

Because the complete 300-epoch training run was performed across multiple Kaggle sessions, the checkpoint-resume procedure should be followed when reproducing the final model.

Validation

Load the desired trained checkpoint and run the validation section to obtain per-subject and aggregate MSE, PSNR and SSIM results.

Inference

Run the final inference section to generate reconstructed NIfTI volumes for the submission subjects.

Results

Final local validation:

MSE: 0.00297211

PSNR: 27.6247778 dB

SSIM: 0.90645168

Trainable parameters: 6.15 M

The final model was also used to generate predictions for the 219 submission subjects.

Citation

Please cite the associated BraTS-Inpainting 2026 paper:

Enhanced 3D U-Net for BraTS Local Synthesis:
Attention, Deep Supervision, and Edge-Aware Inpainting

Disclaimer

This repository is provided for research and reproducibility purposes. The implementation is not a clinically validated diagnostic system.
