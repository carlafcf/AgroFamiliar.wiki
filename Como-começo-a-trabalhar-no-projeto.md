# Baixar IDE, Git, Anaconda

**VSCode:** [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)

**Git (windows):** [https://gitforwindows.org/](https://gitforwindows.org/)

**Python:** [https://www.anaconda.com/](https://www.anaconda.com/)

# Iniciar o projeto

1. Crie uma pasta no seu computador
2. Abra o terminal de comando e busque a pasta que foi criada

`cd Desktop/`

`cd Projeto/`

3. Configure o git:

`git config --global user.name "Primeiro_nome Segundo_nome"`

`git config --global user.email "MY_NAME@example.com"`

4. Clone o repositório

`git clone git@github.com:carlafcf/AgroFamiliar.git`

5. Verifique se os arquivos estão presentes na pasta Projeto

6. Crie um ambiente virtual para trabalhar:

`conda create -n AgroFamiliar django`

# Começando a trabalhar no projeto

1. Abra o terminal de comando e busque a pasta que foi criada

`cd Desktop/`

`cd Projeto/`

2. Ative o ambiente virtual

`conda activate AgroFamiliar`

3. Abra o seu projeto no VSCode e comece a trabalhar
4. Sempre que quiser executar o projeto, execute no terminal o comando:

`python manage.py runserver`

5. Abra o navegador e visite sua página local através do link:

`127.0.0.1:8000`