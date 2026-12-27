# Second Radar

Um segundo mapa dentro do radar.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Second-Radar-Manual-PT.pdf)

![Second Radar](images/second-radar.png)

## Instalar e usar, em resumo

1. Descarrega [`Second-Radar-Setup.exe`](download/Second-Radar-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Second-Radar.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFR2ND` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

O **Second Radar** abre outro radar numa janela, por cima do radar grande. Tem o zoom, o sítio e os níveis só dele.

### Para que serve

- Ter a final num mapa e o setor no outro.
- Ver longe sem perder o zoom do mapa grande.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Second-Radar-Setup.exe`](download/Second-Radar-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Second-Radar.zip`](download/Second-Radar.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Second-Radar.dll`](download/Second-Radar.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Second-Radar-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Second-Radar.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Second-Radar.dll**.
3. Clica em **Second Radar** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Second-Radar.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Second Radar**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### Um radar dentro do outro

![Um radar dentro do outro](images/second-radar-numbered.png)

| N.º | O que é |
|---|---|
| **1** | O radar grande, o de sempre. Aqui mostra o sul de Portugal. |
| **2** | O segundo radar: uma janela à parte. Arrasta-a pela barra de título. |
| **3** | Aqui está mais perto, na final de Faro. O zoom é só dele. |
| **4** | Puxa o canto para mudar o tamanho. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFR2ND` e carrega em <kbd>Enter</kbd>. A janela aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Mexer no mapa

1. Arrasta o mapa para o mover e usa a roda do rato para o zoom.
2. **S000-315** muda os níveis que se veem.
3. **RROff** liga os círculos de distância.
4. Puxa o canto de baixo para mudar o tamanho.
5. Os aviões têm a mesma etiqueta e os mesmos menus nos dois radares.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFR2ND` | Abre ou fecha o segundo radar. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Second-Radar/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Second-Radar
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
