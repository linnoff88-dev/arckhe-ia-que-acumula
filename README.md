# IA que acumula

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**[PortuguÃªs](README.md) Â· [English](README.en.md) Â· [EspaÃ±ol](README.es.md)**

[![Seu Jarvis evolui com vocÃª](guia/assets/banner.jpg)](https://inematds.github.io/ia-que-acumula/guia/)

## O que Ã©

Um Jarvis Ã© um assistente pessoal de IA que vocÃª organiza para o seu trabalho. IA que acumula Ã© um kit de estudo e prÃ¡tica para quem quer comeÃ§ar o prÃ³prio assistente ou melhorar os agentes que jÃ¡ usa. Ele ajuda a guardar instruÃ§Ãµes em arquivos, estudar uma peÃ§a da pasta de um projeto e conferir uma tarefa pequena. Assim, vocÃª pode reaproveitar sua base quando trocar de ferramenta. Os vÃ­deos explicam a ideia antes da parte tÃ©cnica; o exercÃ­cio usa um agente que vocÃª jÃ¡ tenha.

**Guia de uso com os seis vÃ­deos: https://inematds.github.io/ia-que-acumula/guia/**

VersÃ£o: 1.1.0 Â· Python 3.10+ Â· MIT

## VÃ­deos em portuguÃªs

- [VocÃª estÃ¡ aprendendo IA para construir ou para depender?](https://www.youtube.com/watch?v=vB_O6xsU3l8)
- [Seu agente muda de ferramenta e esquece tudo? Construa um Jarvis que evolui](https://www.youtube.com/watch?v=h_-Hup9KPvA)
- [VocÃª consegue comeÃ§ar seu prÃ³prio Jarvis com uma tarefa simples](https://www.youtube.com/watch?v=dKIzL6vfJuI)
- [Executivos vÃ£o suplicar por este conhecimento? Minha visÃ£o para depois de 2027](https://www.youtube.com/watch?v=u5r1WbLCECA)
- [O executivo vai pedir resultado: seu agente consegue provar?](https://www.youtube.com/watch?v=z43_SC4TXqI)
- [Depois de 2027, quem vai conseguir mostrar o que sabe fazer com IA?](https://www.youtube.com/watch?v=mpg1y5G99SQ)

## Primeiro uso

Para executar o kit, use Python 3.10 ou mais recente e um terminal. Para a parte de IA, use um agente ao qual vocÃª jÃ¡ tenha acesso. Os comandos abaixo usam python3, comum em Linux e macOS; no Windows, substitua esse inÃ­cio por py -3. Nenhuma chave de API Ã© necessÃ¡ria ao programa do kit.

```bash
python3 jarvis.py novo meu-jarvis
python3 jarvis.py pacote meu-jarvis > pedido.txt
```

Abra a pasta meu-jarvis no seu agente, ou copie o conteÃºdo de pedido.txt para o chat que vocÃª jÃ¡ usa. PeÃ§a: leia AGENTS.md e TAREFA.md, organize as tarefas e grave resultado.md. Se estiver usando sÃ³ um chat, copie a resposta para um arquivo chamado resultado.md dentro da pasta meu-jarvis. Depois, confira as duas linhas com a fonte.

```text
Ana | revisar proposta | sexta
Bruno | confirmar reuniÃ£o | pendente
```

Os nomes, tarefas e os valores sexta e pendente sÃ£o literais do exercÃ­cio e permanecem em portuguÃªs nos trÃªs idiomas.

```bash
python3 jarvis.py provar meu-jarvis meu-jarvis/resultado.md
```

## Escopo do conferidor

Rode o conferidor depois de salvar a resposta em resultado.md. Ele precisa encontrar Ana, Bruno, sexta associada a Ana e pendente associado a Bruno. CÃ³digo de saÃ­da 0 indica que encontrou essas marcas; nÃ£o Ã© uma validaÃ§Ã£o geral de qualquer resposta de IA.

Use um repositÃ³rio que jÃ¡ esteja na sua mÃ¡quina. Troque /caminho/do/repo pelo caminho real. O registro fica aguardando revisÃ£o; peÃ§a ao agente que explique requisitos, licenÃ§a e uma mudanÃ§a pequena antes de instalar ou executar algo.

```bash
python3 jarvis.py incorporar meu-jarvis /caminho/do/repo --nome ferramenta-1 --aprendizado "Guardar uma prova antes de incorporar"
```

## ConferÃªncia do prÃ³prio kit

Os sete testes verificam preservaÃ§Ã£o de arquivos, pacote de contexto, incorporaÃ§Ã£o sem execuÃ§Ã£o, nomes seguros, repositÃ³rio sem README, link simbÃ³lico e o exemplo positivo/negativo. O pacote publicado tambÃ©m foi extraÃ­do e executado em uma pasta limpa.

```bash
python3 -m unittest -v test_kit.py
```

A curva exponencial Ã© uma ilustraÃ§Ã£o conceitual em portuguÃªs, sem escala numÃ©rica, datas ou previsÃ£o medida. Ela representa a ideia de aceleraÃ§Ã£o; nÃ£o demonstra que toda capacidade de IA cresce assim.

A disputa por profissionais depois de 2027 Ã© a visÃ£o do Nei sobre um cenÃ¡rio possÃ­vel, sem garantia de emprego ou renda.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>