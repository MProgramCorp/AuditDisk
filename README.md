# AuditDisk

AuditDisk é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de monitorar a saúde, a temperatura e o desgaste de SSDs e HDDs no Windows em tempo real, reunindo leitura de saúde e diagnóstico das unidades, acompanhamento ao vivo de leitura e gravação por programa e por arquivo, histórico de consumo de disco, alertas automáticos na bandeja e exportação de relatórios.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o AuditDisk não foi testado!)*
- **Permissões**: Pode ser executado como usuário padrão, mas recomenda-se executar como **Administrador** para leitura completa da saúde (NVMe/SATA), redução de prioridade de disco e visualização detalhada do consumo por disco físico e por arquivo.

O AuditDisk é um aplicativo 100% portátil, pronto para uso direto, sem dependências externas e sem necessidade de instalador.

---

## Funcionalidades

### Unidades & Saúde
- **Painel de Saúde por Unidade**: Exibe um indicador visual circular da saúde de cada SSD (NVMe/SATA) e HDD detectado, com atualização automática a cada 30 segundos ou sob demanda pelo botão **Atualizar Discos**.
- **Métricas de Desgaste & Integridade**: Acompanhe **Total Gravado**, **Total Lido**, horas de uso, temperatura atual, estimativa de vida útil restante, **Reserva livre** (em SSDs NVMe) e contadores físicos como **Erros Físicos**, **Setores Recuperados**, **Setores com Falha** e **Erros de Cabo SATA**.
- **Aviso de Superaquecimento**: Destaca visualmente unidades aquecidas e dispara notificação na bandeja do Windows a partir de **70 °C**, indicando o programa com maior gravação no momento.
- **Diagnóstico Detalhado**: Visualize a tabela completa de atributos de saúde de cada unidade em uma janela dedicada.

### Atividade ao Vivo
- **Gráficos em Tempo Real**: Acompanhe as taxas instantâneas de leitura e gravação dos últimos 60 segundos, com filtro por disco físico (em modo Administrador).
- **Programas**: Liste os programas ativos com filtro por nome e opção **Somente ativos agora**, identificação visual de **Uso Excessivo** e **Disco Limitado**, e ações rápidas para **Reduzir uso de disco (Prioridade Baixa)**, **Abrir local do arquivo** ou **Encerrar Programa**.
- **Arquivos Mais Gravados**: Identifique exatamente quais arquivos e pastas estão recebendo mais gravações na sessão (em modo Administrador), com filtro por nome e menu de botão direito para abrir a pasta ou copiar o caminho.

### Consumo Histórico
- **Histórico Acumulado por Programa**: Identifique quais programas mais gravaram ou leram no disco ao longo do tempo, com colunas de **Total Gravado**, **Média por Dia**, **Alertas de Abuso** e **Última Atividade**, filtrando por período e por unidade física.
- **Exportação de Relatórios**: Exporte o histórico em **Markdown** ou **CSV** com um clique.
- **Manutenção do Histórico**: Limpe dados antigos com mais de 30 dias diretamente pela interface.

### Configurações, Notificações & Bandeja
- **Inicialização com o Windows**: Configure o AuditDisk para iniciar automaticamente ao ligar o computador, abrindo a janela principal ou iniciando minimizado na bandeja do sistema.
- **Notificações na Bandeja**: Controle de forma independente os alertas automáticos de **novos erros físicos no disco (SSD e HD)** e de **gravação fora do normal (> 50 GB/h ou 3x a média)**.
- **Modo Bandeja & Atualizações**: Opção de minimizar para a bandeja ao clicar no botão fechar (`X`), acesso rápido à pasta de dados e verificação automática ou manual de novas versões publicadas no GitHub.

---

## Como usar

1. Faça o download do [AuditDisk v1.1.0](https://github.com/MProgramCorp/AuditDisk/releases/tag/v1.1.0) (versão mais recente).
2. Execute diretamente o arquivo `AuditDisk.exe` — não requer instalação.
3. Caso deseje leitura completa da saúde dos discos, visualização dos arquivos mais gravados e filtro por disco físico, clique em **Reiniciar como Administrador** no aviso superior ou na aba **Configurações**.
4. Navegue pelas abas superiores (**Unidades & Saúde**, **Atividade ao Vivo**, **Consumo Histórico** e **Configurações**) para acompanhar seus discos ou exportar relatórios.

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
