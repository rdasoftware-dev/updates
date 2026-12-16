# RDA Software — atualizações

Repositório **público** só com os **instaladores** do **AguiarConvite** e do **RDA Controle**.
Aqui não existe código-fonte, senha, chave ou dado de cliente.

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `versoes.json` | Última versão de cada aplicativo, data, "o que mudou" e, para cada instalador, endereço, tamanho e SHA-256. |
| `versoes.json.sig` | Assinatura digital (Ed25519) do `versoes.json`, feita pela RDA Software. |
| [Releases](../../releases) | Os instaladores (`.exe` do Windows e `.deb` do Linux Mint/Ubuntu), um conjunto por versão. |

## Como os aplicativos usam

1. Uma vez por dia, o Agente do aplicativo lê o `versoes.json` e confere a assinatura com a chave pública que vai
   dentro do próprio aplicativo. Assinatura errada = ignora.
2. Se houver versão maior que a instalada, mostra no chat o que mudou e o botão **Baixar e instalar**.
3. Ao clicar, baixa o instalador, confere o **SHA-256**, fecha o aplicativo, instala e abre de novo.
4. Só baixa se o computador estiver registrado e liberado pelo administrador.

Quem não tem conta liberada pode até baixar um instalador, mas o aplicativo não funciona sem o registro do
computador e a aprovação do administrador.

## Instalar à mão

- **Windows:** baixe o `.exe` da última Release e abra.
- **Linux Mint / Ubuntu 24.04:** baixe o `.deb` e rode `sudo apt install ./ARQUIVO.deb`.

Para conferir um arquivo baixado: `sha256sum ARQUIVO` deve dar o mesmo número do `versoes.json`.

## Publicar uma versão (só a RDA Software)

Script `publicar-atualizacao.sh` (fica no computador do desenvolvedor, fora deste repositório), assinado com a
chave privada que nunca sai daquele computador.

© RDA Software. Uso dos instaladores somente por clientes autorizados.
