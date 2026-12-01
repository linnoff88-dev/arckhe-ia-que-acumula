# IA que acumula

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**[PortuguêÂªs](README.md) êÂ· [English](README.en.md) êÂ· [EspaêÂ±ol](README.es.md)**

[![Seu Jarvis evolui com vocêÂª](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

## O que êÂ©

Um Jarvis êÂ© um assistente pessoal de IA que vocêÂª organiza para o seu trabalho. IA que acumula êÂ© um kit de estudo e prêÂ¡tica para quem quer comeêÂ§ar o prêÂ³prio assistente ou melhorar os agentes que jêÂ¡ usa. Ele ajuda a guardar instruêÂ§êÂµes em arquivos, estudar uma peêÂ§a da pasta de um projeto e conferir uma tarefa pequena. Assim, vocêÂª pode reaproveitar sua base quando trocar de ferramenta. Os vêÂ­deos explicam a ideia antes da parte têÂ©cnica; o exercêÂ­cio usa um agente que vocêÂª jêÂ¡ tenha.

**Guia de uso com os seis vêÂ­deos: https://linnoff88-dev.github.io/

VersêÂ£o: 1.1.0 êÂ· Python 3.10+ êÂ· MIT

## VêÂ­deos em portuguêÂªs

- [VocêÂª estêÂ¡ aprendendo IA para construir ou para depender?](https://www.youtube.com/watch?v=vB_O6xsU3l8)
- [Seu agente muda de ferramenta e esquece tudo? Construa um Jarvis que evolui](https://www.youtube.com/watch?v=h_-Hup9KPvA)
- [VocêÂª consegue comeêÂ§ar seu prêÂ³prio Jarvis com uma tarefa simples](https://www.youtube.com/watch?v=dKIzL6vfJuI)
- [Executivos vêÂ£o suplicar por este conhecimento? Minha visêÂ£o para depois de 2027](https://www.youtube.com/watch?v=u5r1WbLCECA)
- [O executivo vai pedir resultado: seu agente consegue provar?](https://www.youtube.com/watch?v=z43_SC4TXqI)
- [Depois de 2027, quem vai conseguir mostrar o que sabe fazer com IA?](https://www.youtube.com/watch?v=mpg1y5G99SQ)

## Primeiro uso

Para executar o kit, use Python 3.10 ou mais recente e um terminal. Para a parte de IA, use um agente ao qual vocêÂª jêÂ¡ tenha acesso. Os comandos abaixo usam python3, comum em Linux e macOS; no Windows, substitua esse inêÂ­cio por py -3. Nenhuma chave de API êÂ© necessêÂ¡ria ao programa do kit.

```bash
python3 jarvis.py novo meu-jarvis
python3 jarvis.py pacote meu-jarvis > pedido.txt
```

Abra a pasta meu-jarvis no seu agente, ou copie o conteêÂºdo de pedido.txt para o chat que vocêÂª jêÂ¡ usa. PeêÂ§a: leia AGENTS.md e TAREFA.md, organize as tarefas e grave resultado.md. Se estiver usando sêÂ³ um chat, copie a resposta para um arquivo chamado resultado.md dentro da pasta meu-jarvis. Depois, confira as duas linhas com a fonte.

```text
Ana | revisar proposta | sexta
Bruno | confirmar reuniêÂ£o | pendente
```

Os nomes, tarefas e os valores sexta e pendente sêÂ£o literais do exercêÂ­cio e permanecem em portuguêÂªs nos trêÂªs idiomas.

```bash
python3 jarvis.py provar meu-jarvis meu-jarvis/resultado.md
```

## Escopo do conferidor

Rode o conferidor depois de salvar a resposta em resultado.md. Ele precisa encontrar Ana, Bruno, sexta associada a Ana e pendente associado a Bruno. CêÂ³digo de saêÂ­da 0 indica que encontrou essas marcas; nêÂ£o êÂ© uma validaêÂ§êÂ£o geral de qualquer resposta de IA.

Use um repositêÂ³rio que jêÂ¡ esteja na sua mêÂ¡quina. Troque /caminho/do/repo pelo caminho real. O registro fica aguardando revisêÂ£o; peêÂ§a ao agente que explique requisitos, licenêÂ§a e uma mudanêÂ§a pequena antes de instalar ou executar algo.

```bash
python3 jarvis.py incorporar meu-jarvis /caminho/do/repo --nome ferramenta-1 --aprendizado "Guardar uma prova antes de incorporar"
```

## ConferêÂªncia do prêÂ³prio kit

Os sete testes verificam preservaêÂ§êÂ£o de arquivos, pacote de contexto, incorporaêÂ§êÂ£o sem execuêÂ§êÂ£o, nomes seguros, repositêÂ³rio sem README, link simbêÂ³lico e o exemplo positivo/negativo. O pacote publicado tambêÂ©m foi extraêÂ­do e executado em uma pasta limpa.

```bash
python3 -m unittest -v test_kit.py
```

A curva exponencial êÂ© uma ilustraêÂ§êÂ£o conceitual em portuguêÂªs, sem escala numêÂ©rica, datas ou previsêÂ£o medida. Ela representa a ideia de aceleraêÂ§êÂ£o; nêÂ£o demonstra que toda capacidade de IA cresce assim.

A disputa por profissionais depois de 2027 êÂ© a visêÂ£o do Nei sobre um cenêÂ¡rio possêÂ­vel, sem garantia de emprego ou renda.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>