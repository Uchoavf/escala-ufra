# Escala UFRA

**Universidade Federal Rural da Amazônia — Campus Belém**
**Controle de Frequência e Escala de Trabalho**

---

## Sobre

Aplicação web interativa para controle de frequência mensal de servidores da UFRA. Gera tabela mensal com cálculos automáticos de horas trabalhadas, carga esperada, saldo, horas extras e atrasos, considerando fins de semana e feriados oficiais.

---

## 📌 Entendendo o Calendário UFRA

### Hierarquia do Calendário

O calendário utilizado nesta aplicação segue a seguinte hierarquia:

```
Governo Federal (MGI) — base oficial
  └── Feriados nacionais (Lei Federal)
  └── Pontos facultativos nacionais
       └── Estado do Pará — feriados estaduais
            └── Município de Belém — feriados municipais
                 └── UFRA — calendário administrativo próprio
```

### Como funciona na prática

1. **Governo Federal** publica anualmente uma portaria do MGI (Ministério da Gestão e Inovação) com os feriados e pontos facultativos do ano
2. **A UFRA** adota o calendário do Governo Federal como base e pode:
   - Adicionar **recessos administrativos** (ex: final de ano, carnaval)
   - Definir **pontos facultativos próprios** (ex: aniversário da UFRA)
   - Antecipar ou postergar feriados que caem em fins de semana
3. **Cada ano** a UFRA lança uma portaria/resolução com o calendário oficial

> ⚠️ **Importante:** Os feriados nacionais fixos (como 7 de setembro, 12 de outubro, etc.) e os feriados móveis (Carnaval, Páscoa, Corpus Christi) são calculados **automaticamente** para qualquer ano. O que precisa ser verificado **todo ano** são os pontos facultativos específicos e recessos da UFRA.

---

## 📆 Como Atualizar para o Ano Seguinte

### Passo a passo anual

```javascript
// No arquivo escala_ufra.html, localize a seção CONFIGURAÇÃO:

const ANO_ATUALIZACAO = 2026;  // ← ALTERE AQUI para o novo ano

// E na seção CALENDARIO_UFRA_EXTRAS, adicione o novo bloco:

const CALENDARIO_UFRA_EXTRAS = {
  2026: [ /* datas específicas UFRA 2026 */ ],
  2027: [ /* ← ADICIONE AQUI as datas específicas UFRA 2027 */ ],
};
```

1. **Consulte** o calendário oficial da UFRA para o novo ano (site: ufra.edu.br)
2. **Consulte** a portaria do MGI com os feriados e pontos facultativos do Governo Federal
3. **Compare** com o calendário do ano anterior — identifique diferenças
4. **Atualize** `ANO_ATUALIZACAO` no código para o novo ano
5. **Adicione** as datas específicas da UFRA em `CALENDARIO_UFRA_EXTRAS`
6. **Teste** gerando a tabela de cada mês para verificar se os feriados estão corretos

### O que é automático (não precisa atualizar)

| Item | Cálculo |
|---|---|
| Feriados nacionais fixos | Automático (Lei Federal) |
| Feriados estaduais (PA) | Automático |
| Feriados municipais (Belém) | Automático |
| Carnaval, Sexta-feira Santa | Automático (algoritmo da Páscoa) |
| Corpus Christi | Automático (algoritmo da Páscoa) |
| Fins de semana | Automático |

### O que precisa ser verificado todo ano

| Item | Onde atualizar |
|---|---|
| Pontos facultativos que mudam de data | `CALENDARIO_UFRA_EXTRAS[ano]` |
| Recesso administrativo da UFRA | `CALENDARIO_UFRA_EXTRAS[ano]` |
| Datas comemorativas específicas da UFRA | `CALENDARIO_UFRA_EXTRAS[ano]` |
| Feriados que caem em FDS (se a UFRA antecipar/postergar) | `CALENDARIO_UFRA_EXTRAS[ano]` |
| Feriado/ponto facultativo transferido pelo Governo Federal | Data antiga em `FERIADOS_REMOVIDOS[ano]` + nova data em `CALENDARIO_UFRA_EXTRAS[ano]` |
| `ANO_ATUALIZACAO` | Constante no início do script |

### Ajustar feriados direto no app (sem mexer no código)

Quando um feriado muda de data (ex.: Dia do Servidor 2026, transferido de 28/10 para 30/10), o próprio servidor pode corrigir no quadro **"Feriados do mês"**:

- **📅 Mover** — transfere o feriado para outra data (dd/mm).
- **✖ Não é feriado** — libera o dia para preenchimento normal.
- **↩ Restaurar** — desfaz a remoção de um feriado.
- **＋ Adicionar feriado / ponto facultativo** — marca qualquer data do ano.

Os ajustes ficam salvos no navegador (por ano) e também vão no arquivo JSON do **💾 Salvar**/**📂 Abrir**.

---

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | ✅ Aplicação principal (versão atual — deploy GitHub Pages) |
| `escala_ufra.html` | ✅ Atual — mesmo que `index.html` (renomeado para GitHub Pages) |
| `Escala UFRA - Documentação.md` | ✅ Documentação do projeto (este arquivo) |
| `Planilha de Escala de Trabalho - UFRA.md` | Versão anterior da documentação com código embutido |
| `planilha_escala_trabalho (1).html` | Versão simplificada anterior (mantida como backup) |

---

## Funcionalidades

### ✅ Gerais
- Geração automática da tabela do mês selecionado
- Carga horária diária configurável (4h, 6h, 8h, 9h, 10h)
- Intervalo de almoço configurável (0 a 2h)
- Horários de entrada/saída padrão configuráveis
- Cálculo automático de horas trabalhadas, diferença e saldo
- Destaque visual para horas extras (verde) e atrasos (vermelho)

### ✅ Calendário UFRA Completo (qualquer ano)
- Feriados nacionais fixos (Lei Federal)
- Feriados estaduais do Pará
- Feriados municipais de Belém
- Feriados móveis calculados dinamicamente (Carnaval, Páscoa, Corpus Christi, Sexta-feira Santa)
- Pontos facultativos nacionais e específicos da UFRA
- Recessos administrativos da UFRA (configuráveis por ano)
- Identificação automática de fins de semana e feriados (campos desabilitados)
- **Sistema de calendário anual**: configure apenas o que muda a cada ano

### ✅ Controle por Modalidade
- Presencial 🏢 (fundo verde)
- Remoto 🏠 (fundo azul)
- Híbrido 🔄 (fundo amarelo)
- Contador de horas em tempo real por modalidade
- Totais detalhados no resumo (dias + horas por modalidade)

### ✅ Validação de Horários
- Detecta quando horário de saída é anterior ou igual ao de entrada
- Indicador visual vermelho nos campos inválidos
- Ícone de alerta (!) na coluna de validação
- Dias com erro são contabilizados separadamente no resumo
- Tooltip explicativo ao passar o mouse no ícone

### ✅ Persistência
- Salvamento automático no navegador (localStorage)
- Exportar **um arquivo .csv pronto para o "Envio de Arquivo" (lote) do SIGEPE**, no formato do modelo oficial (ver seção v2.3)
- Salvar planilha como arquivo JSON (com versão e data)
- Carregar planilha a partir de arquivo JSON

### ✅ Navegação
- Navegação entre meses com botões ◀ ▶
- Atalhos de teclado:
  - `Ctrl+G` — Gerar tabela
  - `Ctrl+E` — Exportar CSV do SIGEPE
  - `Ctrl+S` — Salvar planilha (JSON)
  - `Ctrl+O` — Abrir/carregar planilha
  - `Ctrl+L` — Limpar dados

### ✅ Interface
- Design responsivo (desktop e mobile)
- Cards de resumo com totais, médias e distribuição por modalidade
- Toast notifications para feedback de ações
- Tooltips informativos em todos os botões e elementos interativos

---

## Melhorias Implementadas (v2.0)

Em relação às versões anteriores, foram implementadas:

### 1. Sistema de Calendário Anual
- **Antes**: Feriados hardcoded apenas para 2026 — exigia edição manual de todo o código
- **Agora**: Constante `ANO_ATUALIZACAO` e objeto `CALENDARIO_UFRA_EXTRAS` por ano
- Documentação clara no código sobre como atualizar
- Feriados móveis calculados dinamicamente via algoritmo de Gauss
- Intervalo de anos ampliado (5 anos para trás e para frente)

### 2. Validação de Horários
- **Antes**: Nenhuma validação
- **Agora**: Detecção de saída anterior/igual à entrada com destaque visual

### 3. Navegação entre Meses
- **Antes**: Apenas select mês/ano
- **Agora**: Botões ◀ ▶ com indicador visual do mês atual

### 4. Renomeação e Organização
- `planilha_escala_trabalho (1).html` → `escala_ufra.html`
- Código e documentação separados em arquivos distintos

### 5. Feedback Visual Aprimorado
- Toast notifications no lugar de alertas nativos
- Ícone de validação (✓/!) por linha na tabela

### 6. Chave de Storage Padronizada
- `planilhaEscala` → `escalaUFRA`

### 7. Indicador de Versão
- Campo `versao: '2.0'` no JSON exportado

---

## Melhorias Implementadas (v2.1)

### 1. Persistência Multi-Mês (correção crítica)
- **Antes**: o `localStorage` guardava apenas o último mês editado. Ao navegar para outro mês e digitar qualquer coisa, os dados do mês anterior eram perdidos silenciosamente.
- **Agora**: cada mês/ano é salvo em sua própria chave (`escalaUFRA_v3`), então navegar entre meses não apaga mais nada. Dados salvos no formato antigo são migrados automaticamente na primeira abertura.

### 2. Configurações Persistentes
- **Antes**: carga horária, intervalo de almoço e horários padrão voltavam ao valor padrão (8h/1h/08:00–17:00) a cada vez que a página era recarregada.
- **Agora**: essas configurações são salvas e restauradas automaticamente.

### 3. Recesso Administrativo por Intervalo de Dias
- **Antes**: o formato `{ inicio, fim, mes, desc }` documentado para recessos (ex: recesso de fim de ano) nunca funcionava — nenhum dia era marcado como feriado.
- **Agora**: intervalos de dias são expandidos corretamente e cada dia do período é tratado como dia não administrativo.

### 4. Importação de Planilha (Ctrl+O) corrigida para Janeiro
- **Antes**: um arquivo salvo para Janeiro (mês índice `0`) era rejeitado como "estrutura inválida" por um erro de checagem (`0` é falsy em JavaScript).
- **Agora**: a validação verifica corretamente a ausência dos campos, não seu valor.
- Importar um arquivo agora atualiza apenas o mês daquele arquivo, sem apagar os demais meses já salvos.

### 5. Botão "Limpar" agora é por mês
- **Antes**: "Limpar" apagava todos os dados salvos do aplicativo (o que ficou mais arriscado ao passar a guardar vários meses).
- **Agora**: limpa apenas os dados do mês em exibição. Também foi removida uma dupla confirmação redundante ao usar `Ctrl+L`.

---

## Melhorias Implementadas (v2.3)

### 1. Ajuste de feriados direto no app
- **Antes**: quando o Governo Federal transferia um feriado/ponto facultativo (ex.: Dia do Servidor 2026, de 28/10 para 30/10), o dia antigo ficava travado e não podia ser preenchido.
- **Agora**: o quadro "Feriados do mês" tem os botões **Mover**, **Não é feriado**, **Restaurar** e **Adicionar feriado / ponto facultativo**. Os ajustes ficam salvos no navegador (por ano) e vão junto no JSON do Salvar/Abrir.
- Calendário 2026 corrigido no código: Dia do Servidor em 30/10 (nova constante `FERIADOS_REMOVIDOS[ano]` para datas transferidas).

### 2. Exportação única para o SIGEPE
- **Antes**: dois botões (Exportar CSV e SIGEPE CSV) geravam dois arquivos separados.
- **Agora**: um único botão **📊 Exportar** (`Ctrl+E`) gera **um arquivo .csv** igual ao modelo de envio em lote do SIGEPE (`MODELO_OCORRENCIA`):
  - separador `;`, **sem cabeçalho**, uma linha por dia, quebra de linha CRLF, sem BOM;
  - 10 colunas: `Órgão;Matrícula;Tipo Ocorrência;Diploma Legal;Número;Data Pub.;Efeito Fin.;Qtd Horas;Data Início;Data Fim`
  - colunas 4, 5, 6 e 8 ficam vazias; Efeito Financeiro é sempre `SIM`; Data Início = Data Fim (o dia).
  - Exemplo: `26253;1049127;1005;;;;SIM;;01/10/2026;01/10/2026`
  - Códigos: `1005` = presencial (deslocamento) | `1002` = remoto.
- SIAPE e código da Unidade/Órgão são obrigatórios para exportar.
- Histórico: houve versões intermediárias em .xlsx (2 abas, depois 1 aba); foram substituídas pelo CSV porque o SIGEPE só aceita o lote em .csv.

---

## Como Usar

1. Abra o arquivo `escala_ufra.html` em qualquer navegador moderno
2. Selecione o mês e ano desejados
3. Configure carga horária, intervalo de almoço e horários padrão
4. Clique em **Gerar** (ou `Ctrl+G`)
5. Ajuste horários de entrada/saída por dia conforme necessário
6. Selecione a modalidade de trabalho (Presencial/Remoto/Híbrido)
7. Acompanhe os totais nos cards de resumo
8. Exporte o CSV do SIGEPE ou salve como JSON ao final

---

## Estrutura do Código (seções principais)

```
scssCopiarCONFIGURAÇÃO
├── ANO_ATUALIZACAO          ← atualize aqui todo ano
├── FERIADOS_NACIONAIS       ← fixos (não mexer)
├── FERIADOS_ESTADUAIS       ← fixos (não mexer)
├── FERIADOS_MUNICIPAIS      ← fixos (não mexer)
├── PONTOS_FACULTATIVOS      ← fixos (não mexer)
└── CALENDARIO_UFRA_EXTRAS   ← adicione bloco para cada ano

CÁLCULO DE FERIADOS MÓVEIS   ← automático (não mexer)
INICIALIZAÇÃO                ← selects, navegação
VALIDAÇÃO                   ← horários entrada/saída
CÁLCULOS                    ← horas, diferenças
PERSISTÊNCIA                ← localStorage + JSON
GERAR TABELA                ← montagem da tabela HTML
FERIADOS DO MÊS             ← exibição dinâmica
RESUMO                      ← cards de totais
EXPORTAR CSV SIGEPE         ← lote de ocorrências no formato do SIGEPE
ATALHOS DE TECLADO          ← Ctrl+G/E/S/O/L
```

---

## Calendário UFRA 2026 — Recesso de fim de ano

Fonte: PROGEP/UFRA (progep.ufra.edu.br, artigo id=1401). O recesso tem dois períodos, e as unidades organizam revezamento das equipes para manter os serviços essenciais e o atendimento ao público:

| Período | Datas | Como aparece no app |
|---|---|---|
| Natal | 21 a 25/12/2026 | 21–23/12 "Recesso UFRA — Natal"; 24/12 Véspera de Natal (facultativo); 25/12 Natal |
| Ano Novo | 28/12/2026 a 01/01/2027 | 28–30/12 "Recesso UFRA — Ano Novo"; 31/12 Véspera de Ano Novo (facultativo); 01/01 Confraternização Universal |

**Escolha do período:** cada servidor fica de recesso em **um** dos dois períodos. No quadro "Feriados do mês" de dezembro há o seletor **🏖️ Meu período de recesso** com as opções *Natal*, *Ano Novo* e *Não definido*:

- **Natal** — 21 a 23/12 ficam como recesso; 28 a 30/12 ficam liberados para preenchimento.
- **Ano Novo** — 28 a 30/12 ficam como recesso; 21 a 23/12 ficam liberados para preenchimento.
- **Não definido** (padrão) — os dois períodos ficam marcados até o servidor escolher.

A escolha fica salva no navegador (por ano) e vai junto no JSON do 💾 Salvar/Abrir (campo `recessoEscolha`). Feriados e pontos facultativos (24, 25 e 31/12 e 01/01) não mudam com a escolha. Para liberar algum outro dia pontual, use o botão **Não é feriado**.

No código, cada período de recesso em `CALENDARIO_UFRA_EXTRAS` leva o campo `recesso: "natal"` ou `recesso: "anonovo"`.

---

## Tecnologias

- HTML5
- CSS3 (Flexbox, Grid, Gradientes, Animações, Design Responsivo)
- JavaScript (Vanilla, ES6+)
- localStorage para persistência
- Algoritmo de Gauss para cálculo da Páscoa (feriados móveis)

---

## Desenvolvido por

**Ewerton Uchôa** — 2026
