# A sintaxe básica do markdown

[Ir para a página extra](extra)

[Listas](#listas) | [Imagens](#imagens) | [Código](#bloco-de-codigo)

## Parágrafos

Acima esta um cabeçalho de nivel 2
fiz ENTER  na linha acima...

pra criar um paragrafo é uma linha em branco

## Listas

Existem listas ordenadas e listas não-ordenadas 

### Listas Ordenadas

1. batatas
2. cebolas
   1. roxa
   2. branca

3. sal
4. brocolis 
5. menta

### listas não ordenadas

* Bases de dados
* matematica
* estatisticas

+ sti
  + leste
  + leec
  + ualg

- ise
- sght
- esec 

## Marcação "em linha"

_texto em italico_ entre _OU entre *asteristico* (*)

__texto em negrito__ entre dois __ OU dois **asteristicos**


texto ``monoespaçado`` (`codigo`) entre UM ou DOIS acentos graves

texto ~~rasurado~~ entre dois ~~


## Ligações

Para criar um link é preciso indicar o texto que vai aparecer e o LINK de ligação, desta forma:
`[texto](link)`

* [UALG](https://www.ualg.pt)
* [Google search][google]

[google]: https://google.com

## Imagens

Inserir uma imagem é através de um ponto de exclamação ! antes do link

![markdown](https://seekicon.com/free-icon-download/markdown_4.png)


## Bloco de codigo

```python
def soma(lista):
    s = sum(lista)
    return x
```


## Citações

>The Markdown Guide is a free and open-source reference 
>guide that explains how to use Markdown, the simple and easy-to-use 
>markup language you can use to format virtually any document.
