# Agente de Impressão iMesa

Programa para Windows que liga as impressoras térmicas do restaurante ao iMesa. Com ele instalado, os pedidos feitos no iMesa saem impressos na cozinha, no bar e no caixa.

## O que você precisa

- Windows 10 (versão 22H2) ou Windows 11, 64 bits.
- Um computador que fique ligado durante todo o expediente, na mesma rede das impressoras.
- Internet.

> Quem usa iFood ou totem de autoatendimento: atualize para a versão 0.1.3 antes de ligar o totem. Versões anteriores não imprimem o comprovante do totem, e as versões 0.1.0 e 0.1.1 também não imprimem o ticket da cozinha dos pedidos sem mesa (iFood e totem).

## Como instalar

1. Acesse a página de [Releases](../../releases/latest) e baixe o arquivo `iMesa-AgenteImpressao-Setup-0.1.5.exe`.
2. Execute o arquivo baixado.
3. Durante o piloto, o Windows pode mostrar o aviso "editor desconhecido". Isso é esperado. Clique em **Mais informações** e depois em **Executar assim mesmo**.
4. No painel do iMesa, vá em **Configurações → Agente de impressão** e gere o código de pareamento. Digite esse código no programa quando ele pedir.
5. Na janela que abrir, configure as impressoras.
6. Pronto. Quando o ícone perto do relógio estiver **verde**, o agente está funcionando.

## Como conferir o arquivo (SHA-256)

Para ter certeza de que o arquivo baixado está íntegro, abra o PowerShell na pasta do download e rode:

```powershell
(Get-FileHash .\iMesa-AgenteImpressao-Setup-0.1.5.exe).Hash
```

O resultado deve ser igual a:

```
744199c39bf86f211de5dfb6dda5900022caea5e05e2c090eb449a865f6c0878
```

## Suporte

Fale com o suporte do iMesa.
