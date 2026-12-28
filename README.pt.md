# Airport ATIS

O ATIS de qualquer aeroporto, feito e atualizado sozinho.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Airport-ATIS/releases/latest) · [Manual em PDF](manual/Airport-ATIS-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=downloads)

![Airport ATIS](images/airport-atis.png)

## Instalar e usar, em resumo

1. Descarrega [`Airport-ATIS-Quick.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRATIS` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Airport ATIS** escreve o ATIS do aeroporto que ligares no EuroScope e mantém-no atualizado sozinho: tempo, pista em uso, informações e contactos. O texto sai sempre no mesmo formato, e podes mudá-lo à mão.

### Para que serve

- Não ter de escrever o ATIS.
- Mudar à mão só o que quiseres.
- Ter até quatro aeroportos ao mesmo tempo.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Airport-ATIS/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Airport-ATIS-Quick.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Airport-ATIS-Setup.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Airport-ATIS.zip`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Airport-ATIS.dll`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Airport-ATIS-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Airport ATIS** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Airport-ATIS-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Airport-ATIS-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Airport-ATIS.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Airport-ATIS.dll**.
3. Clica em **Airport ATIS** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Airport-ATIS-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Airport-ATIS-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Airport ATIS**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A janela do ATIS

![A janela do ATIS](images/airport-atis-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **SEND NEW ATIS**: manda o que mudaste. Fica amarelo quando há mudanças por mandar. |
| **2** | **BACK TO AUTO**: volta tudo ao automático. |
| **3** | **TEXT**: vê o texto completo. |
| **4** | Diz se o ATIS está ligado. |
| **5** | Pista em uso e tipo de aproximação. |
| **6** | Informações. O que é teu fica a vermelho. |
| **7** | Vento, visibilidade, nuvens, temperaturas e QNH vêm do METAR. |

### Dois aeroportos ao mesmo tempo

![Dois aeroportos ao mesmo tempo](images/atis-two-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Um botão por aeroporto. A verde: ATIS ligado. A azul: o que estás a ver. |
| **2** | O aeroporto da janela. |

### De onde vem cada linha

| O que se vê | Significado |
|---|---|
| **RWY IN USE** | Pistas ativas no EuroScope. Sem nenhuma ativa, a do vento. Se as chegadas e as partidas usam pistas diferentes: **ARR RWY** e **DEP RWY**. |
| **EXP ... APCH** | ILS. Nas pistas portuguesas sem ILS, RNP. Muda-se com um clique. |
| **TRL** | QNH e altitude de transição: em Portugal a do AIP, nos outros a que está no EuroScope. |
| **TWY ... CLSD** | NOTAM, nos aeroportos portugueses. |
| **CTC ...** | Posições ligadas: DELIVERY, GROUND, TOWER, APP ou o centro. |
| O resto | METAR do aeroporto. |

## Passo a passo

### Pôr o ATIS no ar

1. Na janela de ATIS do EuroScope, põe o aeroporto e liga, como sempre.
2. O texto é feito e atualizado sozinho: METAR, pista ou NOTAM novos dão a letra seguinte.
3. Com mais do que um aeroporto, escolhe-o nos botões da esquerda da janela.

### Mudar à mão

1. Abre a janela com `.LFRATIS`.
2. Clica no campo e escreve. Para juntar uma linha, clica em **+ ADD LINE**.
3. Num aeroporto com muitas pistas, escreve-as: `27L`, `27L 27R`, ou `27L/27R` para chegadas e partidas.
4. Carrega em **SEND NEW ATIS**.

### Com outro controlador

1. O que mandares com **SEND NEW ATIS** aparece em poucos segundos na janela dos outros controladores do mesmo aeroporto que também tenham o plugin.

> [!NOTE]
> O vento não se muda à mão. O que escreveres nos campos do tempo vale até ao METAR seguinte.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRATIS` | Abre ou fecha a janela. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| O texto do ATIS é outro. | Espera uns segundos: sem METAR, o EuroScope usa o texto dele. Confirma também que o campo **ATIS maker URL** não está vazio. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Airport-ATIS/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Airport-ATIS
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
