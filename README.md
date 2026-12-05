# desafio-ransomware
# Simulação de Ransomware com Python (Kali Linux)

O objetivo deste laboratório é compreender na prática a mecânica de funcionamento de um ransomware por meio da criptografia simétrica de arquivos em Python dentro de um **ambiente controlado e isolado** (máquina virtual local), documentando cada etapa técnica e as respectivas medidas de defesa.
Este projeto tem finalidade estritamente educacional. Todos os testes foram executados exclusivamente em arquivo fictício dentro de rede local e VM propria

---

## Objetivos do Projeto

* Aplicar conceitos de criptografia simétrica (AES) e manipulação binária de arquivos em um laboratório controlado;
* Compreender na prática o fluxo de cifragem (`encrypter.py`) e restauração (`decrypter.py`) de dados;
* Documentar o raciocínio técnico e utilizar o GitHub para versionamento e exposição do portfólio.

---

## Ferramentas e Arquivos Utilizados

* **Kali Linux** — Sistema operacional utilizado no ambiente virtualizado de testes;
* **Python 3** — Linguagem de programação utilizada no desenvolvimento dos scripts;
* **Biblioteca `pyaes`** — Implementação em Python do algoritmo de criptografia simétrica AES (*Advanced Encryption Standard*);
* **Módulo nativo `os`** — Utilizado para manipulação e remoção de arquivos no sistema operacional;
* **`encrypter.py`** — Script responsável por ler o arquivo alvo, criptografar seu conteúdo e substituí-lo pela versão cifrada;
* **`decrypter.py`** — Script responsável por reverter a cifra utilizando a chave simétrica e restaurar o arquivo original;
* **`teste.txt`** — Arquivo de texto fictício utilizado como alvo controlado durante a simulação.

---

## Passo a Passo da Execução

Passo 1: Preparação do diretório e instalação da biblioteca
No terminal do Kali Linux, foi criada a estrutura de pastas do projeto e instalada a biblioteca `pyaes`:

mkdir -p ~/desafio-ransomware/images && cd ~/desafio-ransomware
pip install pyaes --break-system-packages

Passo 2: Criação do arquivo alvo de teste (`teste.txt`)
Foi gerado um arquivo de texto simples para validar o processo sem afetar arquivos reais do sistema:

echo "Arquivo teste para o projeto de ransomware." > teste.txt


Passo 3: Implementação do script de criptografia (`encrypter.py`)
O script `encrypter.py` realiza a leitura binária (`"rb"`) do arquivo `teste.txt`, remove o arquivo original do diretório, aplica a criptografia simétrica **AES** no modo **CTR** (*Counter Mode*) utilizando uma chave de 16 bytes (`b"testeransomwares"`) e grava o conteúdo cifrado em um novo arquivo com a extensão `.ransomwaretroll`.

Passo 4: Implementação do script de descriptografia (`decrypter.py`)
O script `decrypter.py` executa o processo inverso: lê os bytes do arquivo `teste.txt.ransomwaretroll`, aplica a mesma chave simétrica de 16 bytes para decifrar os dados, remove o arquivo criptografado e recria o arquivo `teste.txt` original.

Passo 5: Validação do ciclo completo no terminal
Os dois scripts foram executados em sequência para comprovar a alteração e a recuperação integral do conteúdo:

cat teste.txt
python3 encrypter.py
ls
cat teste.txt.ransomwaretroll
python3 decrypter.py
cat teste.txt




## Resultados Obtidos

Após a execução do `encrypter.py`, o arquivo original `teste.txt` foi removido e substituído por `teste.txt.ransomwaretroll`, exibindo caracteres ilegíveis no terminal. Em seguida, a execução do `decrypter.py` reverteu a cifra e restaurou o arquivo original intacto (resultados na pasta "images")
