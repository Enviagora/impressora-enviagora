# impressora-enviagora (espelho do endereço antigo)

**Não é aqui que a extensão é desenvolvida.** O código vive em
[enviagora-dev/impressora-enviagora](https://github.com/enviagora-dev/impressora-enviagora).

Máquinas instaladas até a **v16.36.8** procuram atualização em
`https://enviagora.github.io/impressora-enviagora/updates.xml`. Quando o repositório mudou
de organização, esse endereço passou a dar 404 e essas máquinas pararam de atualizar.

Este repositório mantém o endereço antigo vivo: de hora em hora o workflow
`.github/workflows/espelho.yml` copia do endereço oficial (`menu-enviagora.web.app`) o
`updates.xml`, o `config/defaults.json` e o `scripts/instalar.ps1`, confere e publica no
Pages. Se o oficial estiver fora do ar, o espelho mantém a última cópia boa.

Na primeira atualização, a máquina recebe a versão nova, que já procura no endereço novo.
O espelho pode ser apagado quando nenhuma máquina estiver mais abaixo da 16.37.1.

**Não apague nem renomeie este repositório** sem conferir isso antes.
