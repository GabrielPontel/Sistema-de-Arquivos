# Sistema de Arquivos em C

Simulação de um sistema de arquivos feita em C, inspirada no EXT3. O "disco" é uma pasta (`fs/`) com arquivos binários e de texto, e um shell próprio permite criar diretórios e arquivos, navegar entre eles e ver quanto espaço sobrou.

Fiz o projeto em 2025, na disciplina de Sistemas Operacionais do IFSP, com apoio do livro *Sistemas Operacionais Modernos*, de Tanenbaum. A ideia era sair da teoria de inodes e blocos e ter que implementar cada peça.

![Shell do sistema de arquivos em uso](midia/demonstracao.gif)

*Criando um diretório, entrando nele, gravando um arquivo e conferindo o espaço livre. [Vídeo completo](midia/demonstracao.mp4).*

## Como rodar

Precisa de um compilador C (GCC, no Linux ou com MinGW no Windows).

```bash
make
./shell
```

Sem o `make`, o equivalente é `gcc commands.c shell.c -o shell`. No Windows o executável sai como `shell.exe`.

Na primeira execução o programa cria a pasta `fs/` no diretório atual, com o superbloco, a tabela de inodes e os blocos de dados. O estado fica guardado ali, então o que você criar continua existindo na próxima vez que abrir o shell. Para recomeçar do zero, apague a pasta `fs/`.

## Comandos

| Comando | O que faz |
|---|---|
| `mkdir <nome>` | cria um diretório dentro do atual |
| `cd <diretório>` | muda de diretório (aceita `..`, `/` e caminhos) |
| `touch <arquivo>` | cria um arquivo e pede o conteúdo |
| `cat <arquivo>` | mostra o conteúdo de um arquivo |
| `ls` | lista o diretório atual |
| `pwd` | mostra o caminho atual |
| `rm <nome>` | remove um arquivo ou diretório |
| `stat` | mostra espaço livre, blocos livres e tamanho do bloco |
| `help` | lista os comandos |
| `exit` | sai do shell |

No `touch`, digite o texto e termine com **Ctrl+D**. No Linux, aperte Ctrl+D na linha seguinte ao texto; no Windows, aperte Ctrl+D e depois Enter.

Exemplo de sessão:

```
/$ mkdir projeto1
/$ cd projeto1
/projeto1$ touch ola
ola mundo!
/projeto1$ ls
d - 1     .                      128
d - 0     ..                     128
f - 2     ola                     11
```

Na listagem, a primeira coluna é o tipo (`d` diretório, `f` arquivo), depois vem o número do inode, o nome e o tamanho em bytes.

## Limites

A partição simulada tem 10240 bytes, divididos em blocos de 128 bytes (80 blocos). Cada arquivo pode ocupar no máximo 10 blocos, o que dá até 1280 bytes de conteúdo.

## Como funciona

Cada parte do sistema é uma estrutura inspirada no EXT3:

- **Inode:** guarda tudo sobre um arquivo (número, nome, tipo, quantidade de blocos, tamanho e a lista de blocos que ele ocupa).
- **Entrada de diretório:** liga um nome a um número de inode. É o que o `ls` mostra.
- **Mapa de bits dos blocos:** um bit por bloco, 0 para livre e 1 para ocupado. Tem tamanho fixo e custa pouco para guardar e consultar.
- **Lista de inodes livres:** uma lista encadeada em que cada inode livre aponta para o próximo. O primeiro da fila fica no campo `next` do superbloco, então alocar um inode é pegar o da frente.
- **Árvore de diretórios:** as entradas de cada diretório ficam numa árvore binária de busca, comparando os nomes em ordem alfabética. Isso deixa a busca por um arquivo mais rápida do que percorrer uma lista.

## Arquivos do código

- `shell.c`: programa principal, com o laço do prompt.
- `commands.c` e `commands.h`: os comandos do usuário, ligando o que foi digitado às funções internas.
- `structs.h`: estruturas básicas compartilhadas.
- `superblock.h`: informações gerais da partição.
- `inode.h`: leitura, gravação e liberação de inodes.
- `blocks.h`: alocação e liberação de blocos pelo mapa de bits.
- `freespace.h`: controle dos inodes livres.
- `dir_structure.h` e `dir.h`: árvore de entradas e operações sobre diretórios.
- `file.h`: leitura e gravação do conteúdo dos arquivos.
- `util.h`: funções de apoio, como validação de nomes.

O `commands.h` só declara as funções e a implementação está no `commands.c`. Essa separação existe para o `make` compilar os comandos uma vez só e reaproveitar o resultado.

## Autor

Gabriel Pontel de Mori, [GitHub](https://github.com/GabrielPontel)
