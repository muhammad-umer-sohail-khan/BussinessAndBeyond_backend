# how_to_run_backend 
## locally

New developer:
1)Download and Install anaconda from 
https://www.anaconda.com/download/
2) verify installation by typing in CLI
conda --version
3)Create environment by this command
conda create -n env_name python=3.10.13
4)Activate environment by this command
conda activate env_name
5)Install requirement in environment
pip install -r requirement.txt  
6)Now move to horizon_arena_backenc directory run the server by this command
uvicorn app.main:app --reload


## Instance
## In Docker container