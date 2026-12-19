# Radar Político PE: Monitoramento Automatizado de Tendências (Jamildo.com)

Painel e robô de monitoramento editorial (repositório público) desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de Radar Político PE: Monitoramento Automatizado de Tendências (Jamildo.com)](./preview.png)

## Para que serve
Monitora em tempo real o que está subindo na conversa política de Pernambuco, cruzando Trending Topics do X no Recife, buscas em ascensão no Google Trends e manchetes das últimas 24h na imprensa local para antecipar pautas na redação.

## O que o sistema faz
Exibe um painel web escuro (`Radar Político · Pernambuco`) atualizado automaticamente com quatro blocos: tendências do X no Recife com indicador de variação frente à hora anterior (`NOVO`, subida ou queda), buscas em ascensão no Google, detector estatístico de picos (alertas de termos com aumento súbito em janela de 3 horas) e nuvem de termos filtrada (com bloqueio automático de ruído de futebol, BBB e entretenimento).

## Acesso online
- **Interface publicada (GitHub Pages):** https://cynaramaira.github.io/monitoramentopernambuco/

## Como funciona por baixo dos panos
Coletor `scripts/monitor_pe.py` escrito 100% com a biblioteca padrão do Python 3.12 (zero dependências externas via pip), rodando no GitHub Actions (`.github/workflows/monitor.yml`), preservando histórico de picos em `actions/cache@v4` e publicando `dados/painel_pe.json` consumido pelo front-end estático `index.html` no GitHub Pages.

- **Visibilidade e linguagem principal:** Repositório público (Python).
- **Arquivos principais na raiz:** `.gitignore`, `index.html`.
- **Workflows GitHub Actions:** `.github/workflows/monitor.yml`.

## Agendamento e segredos utilizados
Execução automática a cada 30 minutos (`cron: '12,42 * * * *'`) + `workflow_dispatch`. Não exige chaves de API nem segredos pagos.

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística e à rotina da redação. Este `README.md` foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório (sem expor nenhuma credencial ou segredo).
