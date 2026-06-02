# resumo-do-lab
CLOUD AZURE: CONCEITOS FUNDAMENTAIS PARA INICIANTES
1. INTRODUÇÃO À MICROSOFT AZURE
A Microsoft Azure é uma plataforma abrangente de computação em nuvem que permite criar, implementar e gerenciar aplicações e serviços por meio de uma rede global de datacenters mantidos pela Microsoft. Sua proposta central está alinhada ao modelo de negócio "as a service": em vez de a empresa arcar com altos custos iniciais (CapEx) para adquirir e manter servidores e infraestrutura no local (on-premise), ela passa a pagar conforme o uso (OpEx), consumindo apenas os recursos de que realmente necessita. Um lembrete importante: o ambiente de nuvem nada mais é do que o ambiente on-premise virtualizado. Portanto, criar um firewall na nuvem é imprescindível para a segurança, assim como seria em um datacenter físico.

2. CRIAÇÃO DE UMA CONTA AZURE
Para começar a utilizar o Azure, o primeiro passo é criar uma conta. A maneira mais comum para novos usuários é optar pela conta gratuita (free account). O passo a passo resumido é o seguinte:
Acesse o site oficial da Azure e clique em "Comece gratuitamente" (Start free).
Faça login com uma conta Microsoft (Outlook, Hotmail, etc.) ou GitHub, ou crie uma nova conta Microsoft.
Forneça um número de telefone e um cartão de crédito para verificação (o cartão não será cobrado enquanto você estiver dentro dos limites gratuitos).
Após a verificação, sua conta gratuita estará ativa.
Os benefícios da conta gratuita incluem: crédito de US$ 200 para explorar qualquer serviço do Azure durante os primeiros 30 dias; 12 meses de serviços populares gratuitos (como máquinas virtuais, armazenamento, banco de dados SQL); e um conjunto de serviços que são sempre gratuitos, independentemente do tempo de conta. É importante destacar que a conta gratuita é a mesma que as grandes empresas têm acesso; a diferença está na limitação dos recursos pelo valor ou pela região. Se o consumo ultrapassar os limites gratuitos, ou após o término do período promocional, a conta pode ser convertida para o modelo "pay-as-you-go" (pague conforme o uso), sem surpresas, desde que haja monitoramento adequado.

3. MODELOS DE IMPLANTAÇÃO: PÚBLICA, PRIVADA E HÍBRIDA
A Azure suporta três modelos principais de implantação, conforme abaixo.
Nuvem pública: recursos compartilhados, acessados via internet, com pagamento pelo uso.
Nuvem privada: infraestrutura dedicada a uma única organização (pode estar no datacenter da própria empresa). É a opção mais custosa, pois a empresa arca com todo o ambiente.
Nuvem híbrida: integra serviços de nuvem pública com infraestrutura on-premise (ou nuvem privada). Aqui entra o conceito de conectividade expressa, garantindo baixa latência entre os ambientes. Para ambientes híbridos e multi-nuvem, a Azure oferece o Azure Arc, que estende os recursos de gerenciamento da plataforma para servidores, clusters Kubernetes e serviços de dados executados fora dos datacenters da Microsoft, criando uma camada de gerenciamento unificada.

4. SERVIÇOS PRINCIPAIS (IaaS, PaaS, SaaS)
Os três modelos de serviço na nuvem são implementados na Azure da seguinte forma:
IaaS (Infraestrutura como serviço): o cliente gerencia sistemas operacionais, dados, aplicações, runtime e middleware. O provedor gerencia virtualização, servidores, armazenamento e redes. Exemplos na Azure: Máquinas Virtuais (VMs) e contêineres (AKS).
PaaS (Plataforma como serviço): o cliente gerencia apenas dados e aplicações. O provedor gerencia todo o restante (SO, middleware, runtime, virtualização, servidores). Exemplos na Azure: Azure App Service (Web Apps) e Azure SQL Database.
SaaS (Software como serviço): o cliente gerencia (no máximo) os dados do usuário. O provedor gerencia absolutamente tudo. Exemplos na Azure: Microsoft 365, Dynamics 365 e também serviços como Netflix (que executa sobre a Azure).
A Azure oferece dezenas de serviços que se enquadram nesses três modelos, cobrindo computação, armazenamento, redes, bancos de dados, IA, mensageria, identidade e segurança.

5. REGIÕES, ZONAS DE DISPONIBILIDADE E LATÊNCIA
Para resolver o problema de latência (quanto mais distante o datacenter, maior o atraso na resposta), a Microsoft distribui seus datacenters pelo mundo, organizados da seguinte forma:
Região (Region): um conjunto de datacenters interconectados por uma rede de baixa latência, geralmente localizado em uma área geográfica específica (ex.: Brazil South, East US).
Zona de Disponibilidade (Availability Zone): dentro de uma região, grupos de datacenters fisicamente separados, cada um com energia, refrigeração e rede independentes. Zonas diferentes ficam próximas o suficiente para garantir baixa latência, mas distantes para não serem afetadas por uma mesma falha local.
Essa arquitetura permite que o cliente escolha a região mais próxima de seus usuários (reduzindo latência) e, se desejar alta disponibilidade, distribua suas aplicações entre zonas de disponibilidade.

6. FERRAMENTAS DE GERENCIAMENTO
A Azure oferece várias formas de interagir com seus recursos:
Portal do Azure (Azure Portal): interface gráfica baseada na web. É a forma mais intuitiva para a maioria das tarefas administrativas. É possível mudar o layout do Azure para algo mais personalizado – isso é critério próprio, o que for melhor e mais confortável para o usuário. No botão "Todos os serviços", tudo que pode ser realizado no Azure fica à vista, organizado por categorias que vão desde Machine Learning, Máquinas Virtuais até Web & Mobile.
Azure CLI: ferramenta de linha de comando multiplataforma (Windows, macOS, Linux), que utiliza comandos no estilo Bash. É ideal para automação e scripts.
Azure PowerShell: ferramenta de linha de comando que utiliza cmdlets do PowerShell. Funcionalmente equivalente à CLI, com sintaxe diferente (PowerShell vs. Bash).
Cloud Shell: um shell baseado em navegador, acessível diretamente pelo portal, que já vem com Azure CLI, PowerShell e outras ferramentas instaladas. Basta clicar no ícone do Cloud Shell para abrir uma sessão pronta para uso.

7. ACESSO SEGURO COM AZURE BASTION
O Azure Bastion é um serviço gerenciado que fornece uma rede segura para acessar suas máquinas virtuais diretamente pelo portal do Azure, sem a necessidade de um endereço IP público. Ele funciona como um Jump Server (servidor de salto), eliminando a exposição desnecessária das VMs à internet. Com o Bastion, você estabelece uma conexão RDP ou SSH segura, utilizando a própria infraestrutura da rede virtual do Azure, o que reduz drasticamente a superfície de ataque contra o sistema operacional das suas máquinas.

8. MODELO DE CUSTOS (OpEx) E SLA
CapEx vs. OpEx: serviços de nuvem são sempre OpEx (despesa operacional). Em vez de comprar servidores, a empresa paga mensalmente pelo que consumir. Os custos no Azure são baseados em consumo (horas de máquina virtual, GB armazenados, chamadas de API, etc.).
Contrato de Nível de Serviço (SLA): a Microsoft se compromete formalmente com tempos de atividade (uptime) para cada serviço. Por exemplo, uma máquina virtual com duas ou mais instâncias em zonas de disponibilidade pode ter SLA de 99,99%. O SLA define também as políticas de compensação (créditos) caso o compromisso não seja cumprido.

9. VERSÃO PRÉVIA E LIMITAÇÕES DO SLA
Versão Prévia (Preview) é o estágio em que um serviço está começando a ser disponibilizado pela Microsoft. Nessa fase, o serviço não tem garantia formal – trata-se de um teste aberto ao público. Existe a possibilidade de o serviço ser descontinuado ou alterado substancialmente caso não satisfaça a necessidade para a qual foi criado. Por isso, não é possível reclamar com a Microsoft nem exigir compensações caso um serviço em versão prévia seja retirado e os dados eventualmente armazenados sejam perdidos. O SLA (Service Level Agreement) padrão não se aplica a recursos em Preview, cabendo ao usuário avaliar se deseja utilizá-los em cenários não críticos.

10. CONSIDERAÇÕES FINAIS
A Azure, assim como o serviço de lavanderia da analogia apresentada, permite que empresas e desenvolvedores acessem recursos de computação de forma elástica, com pagamento apenas pelo uso e sem o peso dos investimentos iniciais em infraestrutura. Seus principais pontos de atenção para quem está começando são:
Criar uma conta gratuita e explorar os serviços sem custo inicial.
Entender a diferença entre IaaS, PaaS e SaaS para escolher o nível certo de abstração.
Selecionar a região mais próxima dos usuários para reduzir latência.
Monitorar os custos para evitar surpresas na fatura.
Conhecer as ferramentas de linha de comando (CLI, PowerShell) para automação.
Utilizar o Azure Bastion para acesso seguro às VMs, evitando exposição pública desnecessária.
Lembrar que serviços em versão prévia não possuem SLA e podem ser descontinuados.
A plataforma evolui rapidamente (novos serviços e regiões são adicionados regularmente), mas os conceitos fundamentais apresentados aqui permanecem estáveis e são a base para qualquer jornada na nuvem Azure.

