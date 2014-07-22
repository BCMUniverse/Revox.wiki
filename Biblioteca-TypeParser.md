# Funções do typeparser.h
## TypeBuster
type TypeBuster(char content[])

Procura o tipo do arquivo, no seu conteúdo.
* char content[] - conteúdo do arquivo a ser verificado.
* return type - retorna o tipo de arquivo encontrado.

## InitTypeParser
typec InitTypeParser(Type tp1, int mode)

Converte o conteúdo recebido em um formato legível.

Mode igual a 0 -> Interface Gráfica (GUI)

Mode igual a 1 -> Interface em Texto (TUI)
* Type tp1 - conteúdo do arquivo a ser analisado.
* int mode - o modo que o arquivo será analisado.
* return typec - retorna o arquivo analisado.

## TagHeader
char *TagHeader(char *content)

Obtém o Cabeçalho do conteúdo recebido pela rede.
* char *content - todo o conteúdo do arquivo.
* return char* - retorna o cabeçalho do arquivo.

## TagBody
char *TagBody(char *content)

Obtém o corpo do conteúdo recebido pela rede.
* char *content - todo o conteúdo do arquivo.
* return char* - retorna o corpo do arquivo.