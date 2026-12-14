<a id="en"></a>

> 🇵🇹 **Para ler este README em Português, [CLIQUE AQUI](#pt).**

# Digital Twins for Mobility (DT4MOB)

Accelerating digital transformation in Portugal's mobility sector through an advanced digital twins platform.

## About

The Digital Twins for Mobility (DT4MOB) project aims to accelerate digital transformation in Portugal's mobility sector through an advanced digital twins platform. Aligned with the National Strategy for Smart Territories (ENTI) and European guidelines, DT4MOB supports the development and implementation of evidence-based public policies.

At its core, DT4MOB creates dynamic digital representations of road infrastructure, enabling real-time simulations, continuous monitoring, and optimized management of transportation systems.

## Key Features

- **Real-time Monitoring**: Continuous data collection from IoT sensors enabling live traffic flow and infrastructure status monitoring
- **Predictive Analytics**: AI-driven models that forecast maintenance needs and traffic patterns to minimize downtime and costs
- **5G Integration**: Leveraging ultra-low latency and high bandwidth for real-time synchronization across distributed systems
- **Data Security**: Federated learning approaches ensuring privacy compliance while maintaining platform accuracy

## Use Cases

- **Road Infrastructure Monitoring**: Monitoring retaining walls and slopes for enhanced safety and maintenance optimization
- **Climate-Resilient Highway Management**: Fire risk forecasting and climate adaptation strategies for highway operations
- **Traffic Management**: Real-time traffic monitoring and optimization to reduce congestion
- **Road Asset Management**: Comprehensive asset tracking and lifecycle management
- **Road Tolling Optimization**: Dynamic pricing and efficient toll processing systems

## Consortium

| Partner                                                                  | Role               |
| ------------------------------------------------------------------------ | ------------------ |
| [Instituto de Telecomunicações](https://www.it.pt/)                      | Project Lead       |
| [Infraestruturas de Portugal](https://www.infraestruturasdeportugal.pt/) | Strategic Partner  |
| [Brisa](https://brisagroup.pt/)                                          | Industrial Partner |
| [A-to-Be](https://www.a-to-be.com/)                                      | Industrial Partner |
| [IMT](https://www.imt-ip.pt/)                                            | Policy Partner     |

## Funded by

![PRR Logo](logos/prr.png)
![ARTE Logo](logos/arte.png)

## Contact

Email: [jjcf@ua.pt](mailto:jjcf@ua.pt)

## Repository structure

This repository does not contain source code. It aggregates the DT4MOB components as [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules): each component lives in its own repository and has its own README.

### Cloning

```bash
git clone --recurse-submodules https://github.com/ATNoG/dt4mob.git
```

If the repository was already cloned without its submodules:

```bash
git submodule update --init --recursive
```

### Components

| Component                                                                           | Description                                                                                                                       |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [dt4mob-platform](https://github.com/ATNoG/dt4mob-platform)                         | Helm charts that deploy the platform (Eclipse Hono, Eclipse Ditto, Kafka, Keycloak, TimescaleDB) and the platform services below   |
| [dt4mob-gantry-service](https://github.com/ATNoG/dt4mob-gantry-service)             | Bridge that forwards gantry sensor data to the platform                                                                           |
| [dt4mob-sensor-data-conversion](https://github.com/ATNoG/dt4mob-sensor-data-conversion) | Converts OutSight sensor messages into the A-to-Be object structure                                                           |
| [dt4mob-level-ams-loader](https://github.com/ATNoG/dt4mob-level-ams-loader)         | Loads geotechnical assets and their instruments from the Level AMS API into the platform                                          |
| [dt4mob-data-bridge](https://github.com/ATNoG/dt4mob-data-bridge)                   | Polls IPMA, Waze and GeoJSON sources and forwards the normalized data to the platform                                             |
| [dt4mob-meteo-populator](https://github.com/ATNoG/dt4mob-meteo-populator)           | Associates digital twins with their closest IPMA weather stations                                                                 |
| [dt4mob-simulation](https://github.com/ATNoG/dt4mob-simulation)                     | SUMO traffic simulation that streams simulated vehicles to the platform                                                           |
| [dt4mob-A5sim](https://github.com/ATNoG/dt4mob-A5sim)                               | SUMO simulation of a reserved (paid) lane on the A5 highway                                                                       |
| [dt4mob-fireSimulator](https://github.com/ATNoG/dt4mob-fireSimulator)               | Wildfire spread forecasting for highway corridors                                                                                 |
| [dt4mob-VCItrafficML](https://github.com/ATNoG/dt4mob-VCItrafficML)                 | Machine learning pipeline for forecasting hourly traffic flow                                                                     |
| [dt4mob-agent-vci](https://github.com/ATNoG/dt4mob-agent-vci)                       | Multi-agent system for predicting and monitoring highway traffic flow (A20 and A28)                                               |
| [dt4mob-texture-creation](https://github.com/ATNoG/dt4mob-texture-creation)         | Generates textured 3D meshes from point cloud data                                                                                |
| [dt4mob-site](https://github.com/ATNoG/dt4mob-site)                                 | Project website                                                                                                                   |

### Platform services

The services below live in the `services/` folder of [dt4mob-platform](https://github.com/ATNoG/dt4mob-platform/tree/main/services). The historical writer, the historical API and the garbage collector are optional and are enabled through Helm values (see the dt4mob-platform README).

| Service                                                                                                                  | Description                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| [dt4mob-controller](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-controller)                       | Keeps the Hono tenant, the Ditto connections and the system policy in sync with the cluster secrets |
| [dt4mob-certificate-service](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-certificate-service)     | Issues device certificates                                                               |
| [dt4mob-historical-writer](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-historical-writer)         | Writes Ditto events from Kafka to TimescaleDB                                            |
| [dt4mob-historical-api](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-historical-api)               | REST API over the historical data                                                        |
| [dt4mob-garbage-collector](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-garbage-collector)         | Deletes expired digital twins                                                            |

### Documentation

The project deliverables (PDF, in Portuguese), including the D2.A User and Programmer Manuals, are in the [deliverables](deliverables/) folder.

---

<a id="pt"></a>

> 🇬🇧 **To read this README in English, [CLICK HERE](#en).**

# Gémeos Digitais para a Mobilidade (DT4MOB)

Acelerar a transformação digital do setor da mobilidade em Portugal através de uma plataforma avançada de gémeos digitais.

## Sobre

O projeto Gémeos Digitais para a Mobilidade (DT4MOB) tem como objetivo acelerar a transformação digital do setor da mobilidade em Portugal através de uma plataforma avançada de gémeos digitais. Alinhado com a Estratégia Nacional para os Territórios Inteligentes (ENTI) e com as orientações europeias, o DT4MOB apoia o desenvolvimento e a implementação de políticas públicas baseadas em evidência.

No seu núcleo, o DT4MOB cria representações digitais dinâmicas da infraestrutura rodoviária, permitindo simulações em tempo real, monitorização contínua e gestão otimizada dos sistemas de transporte.

## Principais Funcionalidades

- **Monitorização em Tempo Real**: Recolha contínua de dados de sensores IoT que permite acompanhar em direto o fluxo de tráfego e o estado das infraestruturas
- **Análise Preditiva**: Modelos baseados em IA que preveem necessidades de manutenção e padrões de tráfego, minimizando tempos de paragem e custos
- **Integração 5G**: Aproveitamento da latência ultrabaixa e da elevada largura de banda para a sincronização em tempo real entre sistemas distribuídos
- **Segurança de Dados**: Abordagens de aprendizagem federada que garantem a conformidade com a privacidade, mantendo a precisão da plataforma

## Casos de Uso

- **Monitorização de Infraestruturas Rodoviárias**: Monitorização de muros de suporte e taludes para maior segurança e otimização da manutenção
- **Gestão de Autoestradas Resilientes ao Clima**: Previsão do risco de incêndio e estratégias de adaptação climática para a operação de autoestradas
- **Gestão de Tráfego**: Monitorização e otimização do tráfego em tempo real para reduzir o congestionamento
- **Gestão de Ativos Rodoviários**: Acompanhamento abrangente de ativos e gestão do respetivo ciclo de vida
- **Otimização da Portagem Rodoviária**: Preços dinâmicos e sistemas eficientes de processamento de portagens

## Consórcio

| Parceiro                                                                 | Função                       |
| ------------------------------------------------------------------------ | ---------------------------- |
| [Instituto de Telecomunicações](https://www.it.pt/)                      | Coordenador do Projeto       |
| [Infraestruturas de Portugal](https://www.infraestruturasdeportugal.pt/) | Parceiro Estratégico         |
| [Brisa](https://brisagroup.pt/)                                          | Parceiro Industrial          |
| [A-to-Be](https://www.a-to-be.com/)                                      | Parceiro Industrial          |
| [IMT](https://www.imt-ip.pt/)                                            | Parceiro de Políticas Públicas |

## Financiado por

![PRR Logo](logos/prr.png)
![ARTE Logo](logos/arte.png)

## Contacto

Email: [jjcf@ua.pt](mailto:jjcf@ua.pt)

## Estrutura do repositório

Este repositório não contém código-fonte. Agrega os componentes do DT4MOB como [submódulos Git](https://git-scm.com/book/pt-pt/v2/Git-Tools-Submodules): cada componente vive no seu próprio repositório e tem o seu próprio README.

### Clonar

```bash
git clone --recurse-submodules https://github.com/ATNoG/dt4mob.git
```

Se o repositório já foi clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

### Componentes

| Componente                                                                          | Descrição                                                                                                                              |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| [dt4mob-platform](https://github.com/ATNoG/dt4mob-platform)                         | Helm charts que instalam a plataforma (Eclipse Hono, Eclipse Ditto, Kafka, Keycloak, TimescaleDB) e os serviços da plataforma abaixo    |
| [dt4mob-gantry-service](https://github.com/ATNoG/dt4mob-gantry-service)             | Ponte que encaminha para a plataforma os dados dos sensores dos pórticos                                                               |
| [dt4mob-sensor-data-conversion](https://github.com/ATNoG/dt4mob-sensor-data-conversion) | Converte mensagens de sensores OutSight para a estrutura de objetos A-to-Be                                                        |
| [dt4mob-level-ams-loader](https://github.com/ATNoG/dt4mob-level-ams-loader)         | Carrega para a plataforma os ativos geotécnicos e respetivos instrumentos a partir da API do Level AMS                                 |
| [dt4mob-data-bridge](https://github.com/ATNoG/dt4mob-data-bridge)                   | Consulta fontes IPMA, Waze e GeoJSON e encaminha os dados normalizados para a plataforma                                               |
| [dt4mob-meteo-populator](https://github.com/ATNoG/dt4mob-meteo-populator)           | Associa os gémeos digitais às estações meteorológicas do IPMA mais próximas                                                            |
| [dt4mob-simulation](https://github.com/ATNoG/dt4mob-simulation)                     | Simulação de tráfego em SUMO que envia veículos simulados para a plataforma                                                            |
| [dt4mob-A5sim](https://github.com/ATNoG/dt4mob-A5sim)                               | Simulação em SUMO de uma via reservada (paga) na autoestrada A5                                                                        |
| [dt4mob-fireSimulator](https://github.com/ATNoG/dt4mob-fireSimulator)               | Previsão da propagação de incêndios florestais em corredores de autoestrada                                                            |
| [dt4mob-VCItrafficML](https://github.com/ATNoG/dt4mob-VCItrafficML)                 | Pipeline de aprendizagem automática para previsão do fluxo de tráfego horário                                                          |
| [dt4mob-agent-vci](https://github.com/ATNoG/dt4mob-agent-vci)                       | Sistema multiagente para previsão e monitorização do fluxo de tráfego em autoestradas (A20 e A28)                                      |
| [dt4mob-texture-creation](https://github.com/ATNoG/dt4mob-texture-creation)         | Gera malhas 3D com textura a partir de dados de nuvens de pontos                                                                       |
| [dt4mob-site](https://github.com/ATNoG/dt4mob-site)                                 | Website do projeto                                                                                                                     |

### Serviços da plataforma

Os serviços abaixo estão na pasta `services/` do [dt4mob-platform](https://github.com/ATNoG/dt4mob-platform/tree/main/services). O historical writer, a historical API e o garbage collector são opcionais e ativam-se através de valores Helm (ver o README do dt4mob-platform).

| Serviço                                                                                                                  | Descrição                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| [dt4mob-controller](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-controller)                       | Mantém o tenant do Hono, as ligações do Ditto e a política de sistema sincronizados com os segredos do cluster |
| [dt4mob-certificate-service](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-certificate-service)     | Emite certificados de dispositivos                                                                  |
| [dt4mob-historical-writer](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-historical-writer)         | Escreve no TimescaleDB os eventos do Ditto lidos do Kafka                                           |
| [dt4mob-historical-api](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-historical-api)               | API REST sobre os dados históricos                                                                  |
| [dt4mob-garbage-collector](https://github.com/ATNoG/dt4mob-platform/tree/main/services/dt4mob-garbage-collector)         | Elimina gémeos digitais expirados                                                                   |

### Documentação

Os entregáveis do projeto (PDF, em português), incluindo os Manuais do Utilizador e do Programador D2.A, estão na pasta [deliverables](deliverables/)
