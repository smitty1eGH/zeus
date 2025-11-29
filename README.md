# Setup

export NAME=zeus
export ZEUS=/home/smitty1/proj/${NAME}
mkdir ${ZEUS}
cd    ${ZEUS}
uv     init
uv add --dev ipykernel
uv run ipython kernel install --user --env VIRTUAL_ENV $(pwd)/.venv --name=${NAME}

# Commands
uv run --with jupyter jupyter lab

When creating a notebook, select the project kernel from the dropdown. 
Then use 
  !uv add pydantic         to add pydantic to the project's dependencies

# References 
  - https://docs.jupyter.org/en/stable/projects/kernels.html
  - https://github.com/jupyter/jupyter/wiki/Jupyter-kernels
  - https://ipython.readthedocs.io/en/stable/install/kernel_install.html
  - https://docs.astral.sh/uv/guides/integration/jupyter/#using-jupyter-within-a-project




