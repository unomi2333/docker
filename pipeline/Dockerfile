FROM python:3.14.4-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /Code

ENV PATH="/Code/.venv/bin:$PATH"
COPY pyproject.toml .python-version uv.lock ./
RUN uv sync --locked
COPY ingest_data_parquet.py .

ENTRYPOINT ["python","ingest_data_parquet.py" ]