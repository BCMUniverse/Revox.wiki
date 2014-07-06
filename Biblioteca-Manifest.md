# Funções do manifest.h
## IsCached
char *IsCached(char url[])

Verifica se o arquivo está armazenado no cache.
* char url[] - endereço do arquivo a ser verificado.
* return char - conteúdo do arquivo armazenado.

## CopyManifst
char *CopyManifst(char content[], int *i)

Copia linha por linha pulando as linhas de comentários ou espaços.

* char content[] - conteudo a ser dividido em linhas.
* int *i - posição atual da última linha.
* return char - devolve a linha.

## addCache
status addCache(char content[], char address[])

Adiciona arquivos no cache.

* char content[] - conteúdo do arquivo a ser armazenado.
* char address[] - endereço do arquivo a ser armazenado.
* return status - retorna o estado do arquivo.

## InitManifest
status InitManifest(char content[], char url1[])

Inicializa o armazenamento no cache.

* char content[] - conteúdo do arquivo manifest.
* char url1[] - enderço do arquivo manifest.
* return status - retorna o estado do manifest.