# Latihan CI/CD

## Deskripsi
Proyek ini menerapkan otomatisasi CI/CD menggunakan GitHub Actions, Ruff, Black, dan Pytest.

## Cara Menjalankan Lint dan Test

```bash
ruff check .
black --check .
pytest --cov=. --cov-fail-under=80
```

## Pipeline CI
Pipeline melakukan pemeriksaan lint menggunakan Ruff, pemeriksaan format menggunakan Black, serta pengujian menggunakan Pytest.

## Coverage
Batas minimum code coverage ditetapkan sebesar 80%.