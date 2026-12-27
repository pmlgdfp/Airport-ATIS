# LPFR ATIS

O ATIS de Faro, feito e atualizado sozinho.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/LPFR-ATIS-Manual-PT.pdf)

![LPFR ATIS](images/lpfr-atis.png)

### O que é

O **LPFR ATIS** escreve o ATIS de Faro e mantém-no atualizado sozinho: tempo, pista em uso, informações e contactos.

### Para que serve

- Não ter de escrever o ATIS.
- Mudar à mão só o que quiseres.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPFR-ATIS-Setup.exe`](download/LPFR-ATIS-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`LPFR-ATIS.zip`](download/LPFR-ATIS.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`LPFR-ATIS.dll`](download/LPFR-ATIS.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **LPFR-ATIS-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **LPFR-ATIS.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **LPFR-ATIS.dll**.
3. Clica em **LPFR ATIS** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **LPFR-ATIS.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **LPFR ATIS**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### A janela do ATIS

![A janela do ATIS](images/lpfr-atis-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **SEND NEW ATIS**: manda o que mudaste. Fica amarelo quando há mudanças por mandar. |
| **2** | **BACK TO AUTO**: volta tudo ao automático. |
| **3** | **TEXT**: vê o texto completo. |
| **4** | Diz se o ATIS está ligado. |
| **5** | Pista em uso e tipo de aproximação. |
| **6** | Informações. O que é teu fica a vermelho. |
| **7** | Vento, visibilidade, nuvens, temperaturas e QNH vêm do METAR. |

## Passo a passo

### Pôr o ATIS no ar

1. Liga o ATIS como sempre, na janela ATIS do EuroScope.
2. O texto é feito e atualizado sozinho: METAR, pista ou NOTAM novos dão a letra seguinte.

### Mudar à mão

1. Abre a janela com `.LFRATIS` ou em **ATIS:** na barra do radar de solo.
2. Clica no campo e escreve. Para juntar uma linha, clica em **+ ADD LINE**.
3. Carrega em **SEND NEW ATIS**.

> [!NOTE]
> O vento não se muda à mão. O que escreveres nos campos do tempo vale até ao METAR seguinte.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRATIS` | Abre ou fecha a janela. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/LPFR-ATIS/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh LPFR-ATIS
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
