this is a langchain framework learning.
for this the UV is used as a package manager 

`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
-  this is the command to install uv in powershell

## Then in the command prompt initalialize the uv as 
`uv init`

## now cerate a virtual environment
`uv venv`

## Now activate the virtual environment by 
`.venv\Scripts\activate`

## Now create a requirements.txt to get the updated packages
langchain
langchain_community
langchain-openai
langchain-groq
python-dotenv
langchain-google-genai 

## Add it by
`uv add -r requirements.txt`

## Create .env and add the api keys then install for jupytr notebook by
`uv add ipykernel` - it is a kernal just provided to the jupytr notebook
