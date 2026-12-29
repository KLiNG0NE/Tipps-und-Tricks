# Tipps-und-Tricks / Windows / Treiber

## NVIDIA System Management Interface

In der Eingabeaufforderung folgenden Befehl ausführen:

```cmd
nvidia-smi
```

Damit werden Informationen zur Nvidia-Grafikkarte angezeigt.

Beispielausgabe:

```terminal
Tue Dec 29 10:27:16 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 617.42                 KMD Version: 617.42        CUDA UMD Version: 13.4     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                  Driver-Model | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 3060      WDDM  |   00000000:2B:00.0  On |                  N/A |
|  0%   57C    P8             19W /  170W |    2103MiB /  12288MiB |      2%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
```
