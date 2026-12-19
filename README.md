# AuditDisk

AuditDisk é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de monitorar a saúde, a temperatura e o desgaste (TBW) de SSDs e HDDs no Windows em tempo real, reunindo leitura de métricas S.M.A.R.T., acompanhamento ao vivo de leitura e gravação por processo, ranking histórico de consumo de disco, alertas térmicos e exportação de relatórios.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o AuditDisk não foi testado!)*
- **Permissões**: Pode ser executado como usuário padrão, mas recomenda-se executar como **Administrador** (com opção de reinício elevado direto pela interface) para leitura completa de métricas S.M.A.R.T. (NVMe/SATA) e monitoramento detalhado por unidade física.

O AuditDisk é um aplicativo 100% portátil, pronto para uso direto, sem dependências externas e sem necessidade de instalador.

---

## Funcionalidades

### Unidades & Saúde
- **Painel de Saúde por Unidade**: Exibe um indicador visual circular da saúde de cada SSD (NVMe/SATA) e HDD detectado, com atualização automática a cada 30 segundos ou sob demanda.
- **Métricas de Desgaste & Vida Útil**: Acompanhe **Total Escrito (TBW)**, **Total Lido (TBR)**, horas de uso, temperatura atual e estimativa preditiva de vida útil restante.
- **Alerta Térmico Automático**: Destaca visualmente unidades aquecidas e dispara notificação na bandeja do Windows quando a temperatura atinge ou ultrapassa **70 °C**, indicando o processo com maior gravação no momento.
- **Detalhes S.M.A.R.T.**: Visualize a tabela completa de atributos S.M.A.R.T. de cada unidade em uma janela dedicada.

### Monitor ao Vivo (Live I/O)
- **Atividade de Disco em Tempo Real**: Acompanhe as taxas instantâneas de leitura e gravação globais e por processo, com gráfico em tempo real.
- **Filtros Rápidos**: Filtre por unidade física específica, pesquise processos pelo nome ou exiba apenas processos com atividade de disco no momento.
- **Ações por Processo**: Acesse rapidamente ações diretamente a partir da lista de processos monitorados.

### Ranking Histórico (TBW)
- **Consumo Acumulado por Processo**: Identifique quais aplicativos mais gravaram ou leram no disco ao longo do tempo, filtrando por período e por unidade física.
- **Exportação de Relatórios**: Exporte o ranking histórico em **Markdown** ou **CSV** com um clique.
- **Manutenção do Histórico**: Limpe registros antigos com mais de 30 dias diretamente pela interface.

### Configurações & Bandeja do Sistema
- **Inicialização com o Windows**: Configure o AuditDisk para iniciar automaticamente ao ligar o computador, abrindo a janela principal ou iniciando silenciosamente na bandeja do sistema.
- **Modo Bandeja**: Opção de minimizar para a bandeja ao clicar no botão fechar (`X`), mantendo o monitoramento em segundo plano com baixo consumo de recursos.
- **Verificação de Atualizações**: Verifica automaticamente novas versões publicadas no GitHub, com notificação discreta e opção de checagem manual nas configurações.

---

## Como usar

1. Faça o download do [AuditDisk v1.0.0](https://github.com/MProgramCorp/AuditDisk/releases/tag/v1.0.0) (versão mais recente).
2. Execute diretamente o arquivo `AuditDisk.exe` — não requer instalação.
3. Caso deseje acesso completo às métricas S.M.A.R.T. e ao filtro por disco físico, clique em **Reiniciar como Administrador** no aviso superior ou na aba **Configurações**.
4. Navegue pelas abas superiores (**Unidades & Saúde**, **Monitor ao Vivo (Live I/O)**, **Ranking Histórico (TBW)** e **Configurações**) para acompanhar seus discos ou exportar relatórios.

---

## Sugestões e Relato de Problemas

Feedbacks para o projeto são sempre bem-vindos! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova funcionalidade.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Todos os direitos reservados à **MProgram Corp.**

## Notas de Lançamento

Acompanhe o histórico completo de versões na aba [Releases](https://github.com/MProgramCorp/AuditDisk/releases) do AuditDisk.

---

Agradecemos pelo seu apoio contínuo ao **AuditDisk**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
