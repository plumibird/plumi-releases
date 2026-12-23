# Plumi: downloads

Aqui ficam as versões do **Plumi**, o otimizador pra Windows 11 que fala a verdade: cada ajuste diz quando ajuda, quando não faz diferença e qual o risco. E tudo tem volta.

**Baixar a última versão:** [Plumi-Setup.exe](https://github.com/plumibird/plumi-releases/releases/latest/download/Plumi-Setup.exe) (Windows 11, 64 bits, grátis)

Site: [plumibird.github.io](https://plumibird.github.io) · Comunidade: [Discord](https://discord.gg/AX8AQD9GdT)

## O Windows mostrou "O Windows protegeu o computador"?

É normal por enquanto. O instalador ainda não tem certificado digital (assinatura de código), então o Windows mostra "Editor desconhecido". Não quer dizer que tem vírus.

1. Clique em **Mais informações**.
2. Clique em **Executar assim mesmo**.

Baixe o Plumi só por aqui ou pelo site. Cada versão mostra o código SHA-256 do instalador. Pra conferir, rode `Get-FileHash .\Plumi-Setup.exe` no PowerShell e compare os dois códigos.

## Atualizações

O app pergunta antes de procurar versão nova. Se você deixar, ele lê o `latest.json` da última versão daqui e só baixa quando você clica em Atualizar. A atualização é assinada: se a assinatura não bater, nada é instalado.

O código do app não fica neste repositório.
