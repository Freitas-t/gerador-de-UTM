# Gerador de UTMs — Automação de Marketing Digital

Solução desenvolvida com Google Apps Script para automatizar a geração, padronização, encurtamento e armazenamento de URLs de rastreamento, integrada ao Google Sheets.

## Contexto do projeto

O projeto surgiu de uma necessidade operacional real: agilizar a criação recorrente de URLs de rastreamento para campanhas de marketing digital, reduzindo atividades repetitivas, inconsistências de nomenclatura e erros de preenchimento.

A solução centraliza esse processo em uma interface integrada ao Google Sheets, permitindo a geração de links a partir de configurações e regras de negócio predefinidas.

## Resultados operacionais

| Indicador | Resultado |
|---|---|
| Volume médio de utilização | Aproximadamente 200 UTMs por mês |
| Redução estimada do trabalho manual | 40% |
| Padronização | Normalização automática dos parâmetros |
| Rastreabilidade | Registro centralizado dos links gerados |

## Funcionalidades

- Interface interativa por meio de uma barra lateral no Google Sheets.
- Busca de marcas e preenchimento automático das URLs de destino.
- Listas configuráveis de origem, meio e conteúdo.
- Validação de campos obrigatórios.
- Geração de UTMs personalizadas.
- Geração simultânea de links para Facebook e Instagram.
- Geração individual por plataforma.
- Encurtamento automático de links via API do Bitly, conforme regras de negócio.
- Armazenamento automático dos links gerados na planilha.
- Cópia dos links diretamente pela interface.

## Regras de padronização

Os parâmetros são tratados automaticamente pelo sistema:

- Conversão para letras minúsculas.
- Remoção de acentos e caracteres especiais.
- Substituição de espaços por underscores.
- Remoção de underscores duplicados.
- Composição da identificação da campanha com marca, campanha e data de publicação.

Exemplo de transformação:

```text
Campanha: Promoção de Verão!
Resultado: promocao_de_verao
```

Exemplo de URL gerada:

```text
https://example.com/?utm_source=instagram
&utm_medium=social
&utm_campaign=marca_promocao_de_verao_2026_12_22
&utm_content=story
```

## Arquitetura da solução

```text
Interface HTML / JavaScript
            ↓
    Google Apps Script
            ↓
   Validação e normalização
            ↓
       Geração de UTM
            ↓
   Encurtamento via Bitly
       (quando aplicável)
            ↓
        Google Sheets
```

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Google Apps Script | Processamento e automação |
| JavaScript | Lógica e regras de negócio |
| HTML e CSS | Interface do usuário |
| Google Sheets | Configuração e armazenamento |
| API REST do Bitly | Encurtamento de URLs |
| Git e GitHub | Controle de versão |

## Estrutura do projeto

```text
gerador-de-UTM/
├── docs/
├── samples/
├── src/
│   ├── Menu.gs
│   ├── Sidebar.html
│   ├── sidebar.gs
│   ├── utm_generator.gs
│   ├── text_utils.gs
│   ├── sheet_service.gs
│   ├── base_service.gs
│   ├── shortener_service.gs
│   ├── ambienteDeTestes.gs
│   └── appsscript.json
├── .gitignore
└── README.md
```

O código é organizado em módulos com separação de responsabilidades, facilitando a manutenção e a implementação de novas funcionalidades.

## Segurança

A integração com o Bitly utiliza o `PropertiesService` do Google Apps Script para armazenar a credencial de autenticação separadamente do código-fonte.

## Status do projeto

**Operacional e em evolução contínua.**

### Melhorias futuras

- Aprimoramento do tratamento de URLs com parâmetros existentes.
- Revisão da rotina de geração em lote.
- Evolução dos registros de execução.
- Desenvolvimento de uma alternativa própria para encurtamento de URLs.

## Autor

**Thalles Teixeira**  
Analista de Sistemas Jr. | Automação de Processos e Integrações

[LinkedIn](https://www.linkedin.com/in/thalles-teixeira-9597202a4/)
