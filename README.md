# Padronizador de nomes de arquivo

**Português** · [English](README.en.md)

Ferramenta web que transforma títulos bagunçados em nomes de arquivo limpos: é só colar, escolher o formato e copiar.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Demo:** https://maria-brito15.github.io/file-name-standardizer/

![Interface do aplicativo](interface.png)

## Funcionalidades

- Quatro formatos de saída, vistos lado a lado
- Cópia com um clique
- Histórico das últimas 30 conversões
- Tema claro e escuro
- Interface em português e em inglês

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | HTML e CSS |
| Lógica | JavaScript, sem dependências |
| Armazenamento | `localStorage` |
| Hospedagem | GitHub Pages |

## Por que existe

Tirar acentos, trocar espaços por underscores e passar tudo para minúsculas é chato de fazer na mão, e pedir isso a uma IA toda hora também cansa. Deveria ser só um botão. A inspiração foi o [Convert Case](https://convertcase.net/), mas com foco em nomes de arquivo.

## Formatos

| Formato | O que faz | Exemplo |
|---|---|---|
| Completa | Mantém todas as palavras | `aplicacao_de_integrais_e_transformada_de_fourier` |
| Resumida | Remove artigos e preposições | `aplicacao_integrais_transformada_fourier` |
| Compacta | Mantém as 5 primeiras palavras-chave | `aplicacao_integrais_transformada_fourier_transcricao` |
| Abreviada | Usa as 4 primeiras letras de cada palavra | `apli_inte_tran_four_tran` |

Todos aceitam data no início (`AAAAMMDD`), letras maiúsculas e hífens no lugar de underscores.

## Como executar

Use a [versão online](https://maria-brito15.github.io/file-name-standardizer/) ou baixe o projeto e abra o `index.html` no navegador:

```bash
git clone https://github.com/maria-brito15/file-name-standardizer.git
cd file-name-standardizer
```

## Estrutura do projeto

```
index.html      # versão em português
index.en.html   # versão em inglês
script.js       # normalização, formatos e histórico
style.css       # tema e layout
```

## Como funciona

O texto passa por etapas independentes em `script.js`:

1. `TextNormalizer` remove acentos e caracteres especiais.
2. `StopWords` filtra artigos e preposições.
3. `ConversionStrategies` aplica o formato escolhido.
4. `OutputFormatter` cuida do separador, das maiúsculas e da data.

Para criar um formato, basta acrescentar uma chave em `ConversionStrategies`.

---

Desenvolvido por [Duda P. Brito](https://dudabrito.netlify.app/)

Se esta ferramenta te ajudou, [me paga um café no Ko-fi](https://ko-fi.com/dudapbrt) ☕
