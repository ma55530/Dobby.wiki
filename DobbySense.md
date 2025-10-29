# Matrix Factorization Movie Recommender — PyTorch & Vertex AI Ready

This project implements a scalable, Dockerized neural matrix factorization model for large-scale movie recommendations, optimized for production deployment on Google Vertex AI and similar container platforms.

---

## Overview

This system performs collaborative filtering through learned user and movie embeddings, predicting movie ratings and exporting embeddings to Supabase for downstream inference. It handles datasets exceeding 23 million ratings, supports GPU acceleration, and is packaged for cloud deployment with Docker.

---

# Matrix Factorization Movie Recommender — PyTorch & Vertex AI Ready

...

## How the Model Works

The matrix factorization model is designed to learn latent user preferences and movie attributes by decomposing the observed user–movie rating matrix into low-dimensional vectors (embeddings). These embeddings capture abstract features, enabling the model to predict missing ratings based on existing data.

- Each user *u* is represented as a latent vector *p<sub>u</sub>* ∈ ℝ<sup>k</sup>.
- Each movie *m* is represented as a latent vector *q<sub>m</sub>* ∈ ℝ<sup>k</sup>, where *k* is the number of latent factors.
- The predicted rating is given by the dot product of these vectors adjusted by user and movie biases plus a global rating mean:

$$
\hat{r}_{u,m} = \mathbf{p}_u^\top \mathbf{q}_m + b_u + b_m + \mu
$$

- The model parameters (embeddings and biases) are learned by minimizing the mean squared error between predicted and true ratings over the training data.
- Dropout regularization is optionally applied to embeddings during training to prevent overfitting.
- Training uses mini-batch gradient descent with the Adam optimizer and supports gradient clipping to stabilize updates.
- After training, embeddings can be used for recommendation or further downstream machine learning tasks.

---

## Project Structure

- `trainer/mf.py`: Core script with data processing, model training, and export logic.
- `trainer/requirements.txt`: Python dependencies needed for environment setup.
- `trainer/data/ratings.csv`: Ratings dataset (not included; format specified below).
- `Dockerfile`: Defines Docker image for cloud/cloud-native deployment.
- Supabase tables: Used for storing ratings and exported embeddings.

---

## Dataset

### Ratings Data

- Path: `trainer/data/ratings.csv`
- Format: CSV with columns `userId,movieId,rating`.
- Size: Over 23 million entries.
- Ratings from Supabase are dynamically fetched and merged at runtime with local data for training.

---

## Command-Line Interface (CLI)

python -m mf --ratings_csv path/to/ratings.csv --val_size 0.1
--batch_size 2048 --factors 64 --epochs 5 --lr 1e-3
--weight_decay 1e-6 --dropout 0.1 --clip_grad 1.0
--use_cuda --supabase_url <URL> --supabase_key <KEY>
--import_table ratings --movie_export_table movie_embeddings --user_export_table user_embeddings

text

| Flag                  | Type   | Default                    | Description                                              |
| --------------------- | ------ | -------------------------- | -------------------------------------------------------- |
| `--ratings_csv`       | str    | `./data/ratings.csv`       | Path to the ratings CSV file                              |
| `--val_size`          | float  | 0.1                        | Fraction of dataset for validation                        |
| `--batch_size`        | int    | 2048                       | Batch size for training                                   |
| `--factors`           | int    | 64                         | Number of latent factors                                  |
| `--epochs`            | int    | 1                          | Number of epochs                                         |
| `--lr`                | float  | 1e-3                       | Learning rate                                            |
| `--weight_decay`      | float  | 1e-6                       | L2 regularization                                        |
| `--dropout`           | float  | 0.0                        | Dropout rate                                             |
| `--clip_grad`         | float  | None                       | Max norm for gradient clipping                           |
| `--use_cuda`          | flag   | False                      | Enable GPU acceleration                                  |
| `--supabase_url`      | str    | REQUIRED                   | Supabase API URL                                        |
| `--supabase_key`      | str    | REQUIRED                   | Supabase API key                                        |
| `--import_table`      | str    | ratings                    | Table name for importing ratings                         |
| `--movie_export_table`| str    | movie_embeddings           | Table name for exporting movie embeddings                |
| `--user_export_table` | str    | user_embeddings            | Table name for exporting user embeddings                 |

---

## Docker & Vertex AI Deployment

### Dockerfile Overview

- **Base Image**: Official Google Vertex AI PyTorch GPU container.
- Sets working directory, copies code and data, installs dependencies.
- Defines environment variables for deterministic execution and timezone.
- Entrypoint: Runs `mf.py` as a module.

Example:

FROM us-docker.pkg.dev/vertex-ai/prediction/pytorch-gpu.2-4:latest
WORKDIR /trainer
COPY trainer /trainer
RUN pip install --no-cache-dir -r requirements.txt
ENV PYTHONUNBUFFERED=1
PYTHONDONTWRITEBYTECODE=1
TZ=Europe/Zagreb
ENTRYPOINT ["python", "-m", "mf"]

text

### Building & Running

docker build -t matrix-factorization .
docker run --gpus all --rm -it matrix-factorization

text

### Vertex AI Job Submission

- Use Google Cloud Console or SDK to submit this container as a custom training job.
- Vertex AI manages GPU allocation and execution.
- Command-line parameters can be specified dynamically.

---

## Output & Results

- Prints validation RMSE per epoch.
- Exports user and movie embeddings as JSON arrays to Supabase.
- Embeddings can be used for recommendations or further processing.

---

## Troubleshooting & Notes

- Ensure sufficient memory/storage for large datasets.
- Supabase credentials required for smooth integration.
- CUDA-compatible Docker image and drivers required for GPU support.
- Validate the formatting of the ratings dataset.

---

## License

This project is licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License.

You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

---

## References

- [PyTorch Documentation](https://pytorch.org/docs/stable/)
- [Google Vertex AI custom containers](https://cloud.google.com/vertex-ai/docs/training/deploying-containers)
- [Supabase Python client](https://github.com/supabase/supabase-py)
- [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)