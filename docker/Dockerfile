# WP3 scaffolding — not yet exercised/verified; see docs roadmap.
FROM python:3.11-slim

WORKDIR /app
RUN pip install --no-cache-dir uv
COPY pyproject.toml uv.lock README.md /app/
RUN uv sync --frozen --no-install-project
COPY configs /app/configs
COPY src /app/src
CMD ["uv", "run", "--no-sync", "python", "-m", "src.cli", "run", "--dataset", "run2012bc_doublemuparked", "--stage", "all"]
