# Modelo de Monografia IFSC

Este é um modelo de monografia para o Instituto Federal de Santa Catarina (IFSC).

## Iniciando

Para usar este modelo você precisa da ter uma distribuição LaTeX instalada ou usar um serviço online como o [Overleaf](https://www.overleaf.com/).

### Instalação local

Para instalar localmente no sistema operacional openSUSE Tumbleweed, utilize o guia que está no repositório [Preparando o seu computador para a Engenharia de Telecomunicações](https://github.com/jpmsb/preparando-computador-para-engenharia-de-tele/blob/main/guias-de-aplicacoes/TexLive.md).

Para outras distribuições e sistemas operacionais, como Mac OS ou Windows, consulte a documentação do [TexLive](https://tug.org/texlive/).

### Compilação

**Esta seção é destinada para o uso no ambiente local**. Para o uso no Overleaf ou em outros serviços online, a própria plataforma já irá realizar o processo de forma semi-automática.

A compilação deve ser feita através do comando abaixo:

```bash
./compilar --full
```

Em caso de sucesso, será gerado o arquivo `monografia.pdf` na raiz do projeto.

Em caso de erro, o script irá exibir a mensagem de erro e o arquivo `compile.log` será criado na raiz do projeto.

### Configuração da extensão LaTeX Workshop do Visual Studio Code

A extensão [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) funciona em qualquer editor derivado do Visual Studio Code.

Para configurar a extensão, o arquivo `settings.json` será editado para incluir o script mencionado acima como método de compilação. **O foco desse guia será em sistemas Linux**.

O arquivo `settings.json` pode ser encontrado no diretório `~/.config/Code/User/`. Você pode testar com o comando:

```bash
ls -l ~/.config/Code/User/settings.json
```

Nele, será localizada a chave `latex-workshop.latex.tools`, que é um array de objetos JSON. Cada objeto representa um método de compilação. O método de compilação que será adicionado será o seguinte:

```json
{
    "name": "compilar_tudo",
    "command": "./compilar",
    "args": [],
    "env": {}
}
```

Deverá ficar parecido com o trecho abaixo:

```json
{
    "latex-workshop.latex.tools": [
        {
            "name": "compilar_tudo",
            "command": "./compilar",
            "args": [],
            "env": {}
        },
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        }
        .... resto do arquivo ...
    ]
}
```

Em seguida, é preciso adicionar a receita de compilação na chave `latex-workshop.latex.recipes`, que também é um array de objetos JSON. A receita de compilação que será adicionada será a seguinte:

```json
{
    "name": "compilar_tudo",
    "tools": [
        "compilar_tudo"
    ]
}
```

Deverá ficar parecido com o trecho abaixo:

```json
{
    "latex-workshop.latex.recipes": [
        {
            "name": "compilar_tudo",
            "tools": ["compilar_tudo"]
        }
    ]
}
```

Caso queira, todas as outras receitas de compilação podem ser comentadas, desabilitando-as com o símbolo `//`.

Para configurar a compilação automática, é preciso adicionar a chave `latex-workshop.latex.autoBuild.run` com o valor `onSave`. Com isso, a cada vez que o arquivo for salvo, o LaTeX Workshop irá compilar o documento. Para facilitar, essa chave pode ser adicionada no início do arquivo `settings.json` como mostrado abaixo:

```json
{
    "latex-workshop.latex.autoBuild.run": "onSave"
}
```