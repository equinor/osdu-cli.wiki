## Developer Help and Documentation

TODO: temporary setup steps

python -m venv .env

.env\Scripts\activate.bat
pip install -e .
pip install -r requirements.txt

scripts\verify.bat lint
scripts\verify.bat tests

set TOX_DISCOVER=C:\Applications\miniconda3\envs\py39\python.exe

tox

TODO: Create our own dev wiki based on this
