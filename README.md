# validadorSPED

Dockurr Windows com os arquivos para o PVA

Instruções de uso:
1. Instale o Docker em sua máquina.
2. Baixe este repositório.
3. Baixe o arquivo do PVA Validador SPED e coloque na pasta `shared` (crie a pasta se não existir).
4. Baixe o arquivo do instalador do Java e coloque na pasta `shared`.   
5. Navegue até o diretório do repositório no terminal.
6. Execute o comando:
    ```bash
    docker-compose up -d
    ```
7. Aguarde o download e a inicialização do contêiner.
8. Acesse o Windows, em um navegador de internet, acesse http://localhost:8006
9. No Windows Explorer, acessea o diretório `\\host.lan` para encontrar os arquivos compartilhados.
10. Instale o Java e o PVA Validador SPED dentro do Windows.
11. Para parar o contêiner, execute:
    ```bash
    docker-compose down
    ```# validadorSPED
