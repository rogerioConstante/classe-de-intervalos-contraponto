# Classe de Intervalos

Plugin para o **MuseScore Studio 4** que analisa exercícios de contraponto
atonal e escreve na partitura as **classes de intervalos** entre as vozes,
abaixo de cada pauta. Funciona com 2 ou mais vozes.

**Versão atual:** 0.3 · [Histórico de versões](CHANGELOG.md) · Licença [GPL-3.0](LICENSE)

![Classes de intervalos escritas pelo plugin na partitura](https://github.com/user-attachments/assets/340cd47d-6243-46cf-a02a-d88458757e98)

## Notação

Cada intervalo harmônico é reduzido à sua classe de intervalos, de **0 a 6**
(número de semitons, desconsiderando oitavas e inversões):

| Classe | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Intervalos | U, 8ª | 2ªm, 7ªM | 2ªM, 7ªm | 3ªm, 6ªM | 3ªM, 6ªm | 4ªJ, 5ªJ | trítono |

Quando uma voz se mantém e a classe não muda, o número não é repetido.

## Instalação

1. Baixe o plugin: clique em **Code ▸ Download ZIP** nesta página (ou baixe
   uma versão específica na aba **Tags**).
2. Descompacte e copie a pasta **`ClasseIntervalos`** inteira (com o
   `ClasseIntervalos.qml` e o `Intervalos.png`) para a pasta de plugins do
   MuseScore:
   - **Windows:** `Documentos\MuseScore4\Plugins\`
   - **macOS:** `~/Documents/MuseScore4/Plugins/`
   - **Linux:** `~/Documentos/MuseScore4/Plugins/` (ou `~/Documents/MuseScore4/Plugins/`)

   A pasta exata pode ser conferida em **Editar ▸ Preferências ▸ Pastas ▸ Plugins**.
3. No MuseScore, abra **Plugins ▸ Gerenciar plugins**, encontre
   **Classe de Intervalos** e clique em **Ativar**.
4. O plugin passa a aparecer em **Plugins ▸ Contraponto ▸ ClasseIntervalos**.

## Como usar

1. Escreva o contraponto na partitura, uma voz por pauta.
2. Opcionalmente, selecione o trecho ou as pautas desejadas. Sem seleção, a
   partitura inteira é analisada.
3. Execute o plugin. As classes são escritas como texto de pauta e podem ser
   apagadas ou editadas normalmente (**Ctrl+Z** desfaz).

## Versões anteriores

- **MuseScore 3 e MuseScore 4.0 a 4.3:** use a tag [`v0.1`](../../tree/v0.1).

## Plugins relacionados

- [Intervalos](https://github.com/rogerioConstante/intervalos-contraponto):
  escreve os intervalos (tonais) entre as vozes.
- [Analisador de Contrapontos](https://github.com/rogerioConstante/analisador-de-contrapontos)
  e [Bathe's Table](https://github.com/rogerioConstante/bathe-table-plugin).

## Autor

Rogério Tavares Constante. Desenvolvido no âmbito do projeto
*Harmonia e Contraponto*.

Sugestões e relatos de problemas são bem-vindos na aba **Issues**.
