## Demonstração do projeto

[![ARTEX PT-BR - Demonstração](https://img.youtube.com/vi/mIpoU_loZ8I/hqdefault.jpg)](https://youtu.be/mIpoU_loZ8I)

Clique na imagem para assistir ao vídeo.
# ARTEX 2.0 — Inteligência Multiagente

**Segurança cibernética • Inteligência artificial local • Português Brasil**

![Version](https://img.shields.io/badge/Versão-2.0-blue)
![Language](https://img.shields.io/badge/Idioma-PT--BR-green)
![AI](https://img.shields.io/badge/IA-Ollama-orange)
![Platform](https://img.shields.io/badge/Plataforma-Linux-yellow)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

## Sobre o ARTEX

O ARTEX é uma plataforma multiagente voltada à auditoria de segurança cibernética, organização de evidências, análise de resultados e geração de relatórios técnicos.

Esta edição prioriza o Português Brasil e a utilização de inteligência artificial local por meio do Ollama, sem cobrança por chamadas de API.

## Principais funcionalidades

- Interface com suporte ao Português Brasil.
- Inteligência artificial local via Ollama.
- Suporte opcional a provedores externos de IA.
- Sistema multiagente.
- Organização de tarefas e evidências.
- Relatórios técnicos.
- Gerenciamento de modelos de inteligência artificial.
- Configuração inicial simplificada.
- Autenticação e controles de autorização.
- Arquitetura baseada em Docker.

## Inteligência artificial

O Ollama é o provedor padrão, utilizando o modelo Llama 3.2.

Também é possível configurar provedores externos compatíveis, como OpenAI e Anthropic.

O uso de modelos locais não exige uma chave de API comercial. Provedores externos podem cobrar pelo processamento.

## Hospedagem em VPS

Para executar o ARTEX em um servidor dedicado, recomenda-se utilizar Ubuntu 24.04 LTS.

Caso ainda não possua uma VPS, conheça os planos da Hostinger:

**[Contratar uma VPS na Hostinger](https://www.hostinger.com/br?REFERRALCODE=O1MHEMERSKGP)**

Este é um link de indicação que poderá gerar benefícios ao responsável pela divulgação. A contratação da VPS é opcional e possui custos próprios.

## Requisitos recomendados

| Componente | Recomendação inicial |
|---|---|
| Sistema operacional | Ubuntu 24.04 LTS |
| Processador | 4 a 8 vCPUs |
| Memória RAM | 16 GB ou mais |
| Armazenamento | 80 GB SSD ou mais |
| Contêineres | Docker e Docker Compose |
| Inteligência artificial | Ollama |

Os requisitos são estimativas e variam conforme o modelo de IA e a carga de trabalho.

## Instalação e configuração

Consulte os arquivos `INSTALL.md` e `GUIA-PTBR.md` incluídos no código-fonte para obter as instruções de instalação, configuração do ambiente Docker e inicialização do Ollama.

A edição inclui os seguintes scripts:

- `iniciar-ollama.sh`: configuração dos serviços e do modelo local.
- `configurar-conta.sh`: configuração inicial da conta administrativa.

A interface utiliza, por padrão, o endereço local:

`http://127.0.0.1:8787`

Não exponha a interface administrativa nem a API do Ollama diretamente à internet.

## Como utilizar

Após configurar o ambiente:

1. Acesse a interface administrativa.
2. Autentique-se com a conta configurada.
3. Consulte o menu Guia ARTEX.
4. Verifique a configuração do provedor de inteligência artificial.
5. Utilize o ambiente exclusivamente para auditorias autorizadas.
6. Revise as evidências e os relatórios apresentados.

## Segurança e responsabilidade

O ARTEX destina-se a profissionais de segurança, pesquisadores, estudantes e administradores de sistemas.

Utilize exclusivamente em ambientes próprios, laboratórios isolados ou sistemas para os quais exista autorização expressa.

## Status do desenvolvimento

Esta versão é experimental.

A tradução integral, a reescrita completa dos agentes e os testes de execução em produção ainda estão em desenvolvimento.

## Licença

Consulte o arquivo de licença original distribuído com o código-fonte. Os direitos e créditos dos desenvolvedores originais devem ser respeitados.

---

**ARTEX 2.0 — Inteligência artificial aplicada à segurança cibernética.**
