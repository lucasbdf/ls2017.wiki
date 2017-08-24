## **Crie o comando necessário para realizar as seguintes tarefas.**

a)Comando necessário para exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.

-> $ vim < nome do arquivo >

b)Comando necessário para apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.

-> $ find *.java

c)Assumindo que todos os arquivos de teste cujos nomes possuem o sufixo Test.java, comando necessário para contar quantos desses arquivos estão presentes em um dado diretório.

-> $ ls *Teste.java | wc -l

d)Comando necessário para listar todos os arquivos com a extensão .java que possuem como parte do seu conteúdo a sequência de caracteres main.

-> $ ls -f main.java

## **Atividade Supervisionada**

(i) qual a função do comando history

-> A função do comando history é permitir a visualização dos ultimos comandos executados, podendo executar um comando dentre os listados e alterar o histórico

(ii) qual o utilitário empregado para exibir a documentação de determinado comando?

-> $ man < comando >

(iii) qual a função do utilitário ou comando rsync?

-> A função do rsync é transferir, copiar e atualizar arquivos

(iv) qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?

->$ tail < nome do arquivo >

