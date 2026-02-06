FROM python:3.10-slim

# Force single-threaded BLAS (SEED VM FIX)
ENV OPENBLAS_NUM_THREADS=1
ENV MKL_NUM_THREADS=1
ENV NUMEXPR_NUM_THREADS=1
ENV OMP_NUM_THREADS=1

WORKDIR /app

COPY . /app

RUN pip install --no-cache-dir --progress-bar off -r requirements.txt

EXPOSE 5000

CMD ["python", "app.py"]

