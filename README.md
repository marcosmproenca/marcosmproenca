# Marcos Proença

Engenheiro de infraestrutura e automação. Trabalho com Linux, redes, monitoramento, Docker, Python, Ansible/AWX, NetBox e integrações para operações de TI e pequenas empresas.

- Site: https://marcosmproenca.github.io
- LinkedIn: https://www.linkedin.com/in/marcosdeproenca/
- E-mail: marcosm.proenca@icloud.com

## Automação, infraestrutura e Service Desk

- [awx-ops-playbooks](https://github.com/marcosmproenca/awx-ops-playbooks) — playbooks Ansible seguros para AWX (healthcheck, expiração TLS, limpeza de logs em simulação e backup de configuração com SHA-256).
- [netbox-drift-audit](https://github.com/marcosmproenca/netbox-drift-audit) — compara o inventário do NetBox contra CSV de varredura ou facts do Ansible e relata divergências de host, IP e status.
- [netbox-csv-sync](https://github.com/marcosmproenca/netbox-csv-sync) — valida planilhas CSV de equipamentos, exibe alterações em `--dry-run`, gera inventário para Ansible e cria registros ausentes no NetBox.
- [service-desk-triage](https://github.com/marcosmproenca/service-desk-triage) — CLI e webhook para triagem e diagnóstico de chamados de Service Desk, com mascaramento de dados sensíveis, trava de segurança e LLM opcional (OpenAI, Gemini, Ollama ou offline).
- [backup-verify](https://github.com/marcosmproenca/backup-verify) — verifica integridade, idade, tamanho e hash SHA-256 de backups (`.tar.gz`, `.zip`) e avisa por webhook em falha.
- [log-triage](https://github.com/marcosmproenca/log-triage) — analisa logs de Linux, Nginx, Docker e Zabbix e gera resumo de incidentes em Markdown ou JSON.

## Projetos web (com demo)

- [site-comercial-base](https://github.com/marcosmproenca/site-comercial-base) ([demo](https://marcosmproenca.github.io/site-comercial-base/)) — site comercial simples em HTML, CSS e JS com `config.js` único e formulário pronto para webhook.
- [orcamento-simples](https://github.com/marcosmproenca/orcamento-simples) ([demo](https://marcosmproenca.github.io/orcamento-simples/)) — gerador de orçamento e proposta comercial no navegador com impressão limpa em PDF.
- [painel-sla-csv](https://github.com/marcosmproenca/painel-sla-csv) ([demo](https://marcosmproenca.github.io/painel-sla-csv/)) — painel de indicadores e SLA a partir de arquivos CSV, processado localmente no navegador.
- [agendamento-zap](https://github.com/marcosmproenca/agendamento-zap) ([demo](https://marcosmproenca.github.io/agendamento-zap/)) — pedido de agendamento por serviço, data e horário que abre o WhatsApp com o texto preenchido.
- [calc-subrede](https://github.com/marcosmproenca/calc-subrede) ([demo](https://marcosmproenca.github.io/calc-subrede/)) — calculadora IPv4/CIDR com divisor de sub-redes e checklist de manutenção exportável.

## Tecnologias

- **Automação e código:** Python, Bash, PowerShell, n8n, APIs REST, HTML/CSS/JS
- **Infraestrutura:** Linux, Windows Server, Docker, Ansible/AWX, GitHub Actions, VMware, Proxmox
- **Monitoramento e dados:** Zabbix, Grafana, NetBox, Power BI, SQL
- **Redes:** Cisco, Fortinet, VPN, TCP/IP, Azure AD / Microsoft 365
