# MoonLightShell 🌙

Um tema minimalista, elegante e focado em produtividade para o **Oh My Posh**. 

Inspirado na estrutura do *AtomicBit*, este tema traz uma paleta de cores neutras — tons de cinza carvão, off-white e um toque de amarelo palha — para oferecer um visual limpo e moderno ao seu terminal.

## 🎨 Visual
O `MoonLightShell` prioriza a legibilidade. Ele agrupa informações cruciais (sistema, diretório atual e branch do Git) em blocos coesos, mantendo o espaço de digitação livre na segunda linha.

## 🚀 Como instalar

### 1. Requisitos
* **Oh My Posh:** Certifique-se de ter o [Oh My Posh](https://ohmyposh.dev/) instalado no seu sistema.
* **Nerd Fonts:** Para que os ícones (como o logo do SO e o símbolo do Git) apareçam corretamente, você deve ter uma *Nerd Font* instalada e configurada no seu terminal (recomendo a *FiraCode* ou *JetBrainsMono*).

### 2. Configuração no Fish Shell
1. Salve o arquivo `moon-light-shell.omp.json` na sua pasta home (`~/`).
2. Abra seu arquivo de configuração do Fish:
   ```fish
   nano ~/.config/fish/config.fish
3. Adicione a seguinte linha ao final do arquivo:
    ```fish
    oh-my-posh init fish --config ~/moon-light-shell.omp.json | source
4. Salve (Ctrl+O, Enter) e saia (Ctrl+X).

5. Reinicie o terminal ou digite:
   ```fish
   source ~/.config/fish/config.fish

## ⚙️ Código do Tema
A configuração é baseada em JSON e pode ser facilmente ajustada:
 ```json
    {
  "$schema": "https://raw.githubusercontent.com/JanDeDobbeleer/oh-my-posh/main/themes/schema.json",
  "blocks": [
    {
      "alignment": "left",
      "type": "prompt",
      "segments": [
        {
          "foreground": "#FEF9E7",
          "style": "plain",
          "template": "",
          "type": "text"
        },
        {
          "background": "#FEF9E7",
          "foreground": "#333333",
          "style": "plain",
          "template": " {{ .UserName }} ",
          "type": "session"
        },
        {
          "background": "#FFF59D",
          "foreground": "#333333",
          "style": "plain",
          "template": "  {{ .Path }} ",
          "type": "path"
        },
        {
          "foreground": "#FFF59D",
          "style": "plain",
          "template": "",
          "type": "text"
        }
      ]
    },
    {
      "alignment": "left",
      "newline": true,
      "type": "prompt",
      "segments": [
        {
          "foreground": "#FFF59D",
          "style": "plain",
          "template": "❯ ",
          "type": "text"
        },
        {
          "foreground": "#888888",
          "style": "plain",
          "template": " {{ .HEAD }} ",
          "type": "git"
        }
      ]
    }
  ],
  "version": 2
}
```

## 🛠️ Personalização
Cores: Você pode alterar os valores hexadecimais (ex: #333333) para combinar com o seu papel de parede ou tema do editor de código.

Criado com foco em simplicidade e estilo.


---

### Dica rápida:
Como você já tem o código e o nome do arquivo, ao subir isso para o seu repositório no GitHub, esse `README.md` fará com que qualquer pessoa (ou você mesmo no futuro) saiba exatamente como instalar e configurar seu tema em segundos!
