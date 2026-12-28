# DataTable

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | Português (Brasil)

Módulo para a visualização em cartões do IP-Symcon, de Ueli Schweizer / Cassanis Automation.
Prefixo: `DATAT`.

O DataTable gerencia um pequeno conjunto de dados estruturados, por exemplo dados de
clientes, uma lista de aniversários ou um diário de bordo de veículo. Os campos são
definidos na configuração da instância, e os registros são editados em um cartão HTML.
Vários clientes podem trabalhar ao mesmo tempo.

## Índice

1. [Requisitos](#1-requisitos)
2. [Instalação e primeiro teste](#2-instalação-e-primeiro-teste)
3. [Campos](#3-campos)
4. [Título do registro e ordenação](#4-título-do-registro-e-ordenação)
5. [Cartão](#5-cartão)
6. [Alterar a definição dos campos](#6-alterar-a-definição-dos-campos)
7. [Funções de script](#7-funções-de-script)
8. [Limites](#8-limites)
9. [Apoio](#9-apoio)
10. [Histórico de versões](#10-histórico-de-versões)

## 1. Requisitos

- IP-Symcon 8.1 ou superior.
- O DataTable é exibido como um cartão normal. A partir da versão 9.1, também pode ser
  exibido em tela cheia.

## 2. Instalação e primeiro teste

1. Instale a biblioteca pela Module Store ou pelo Module Control e crie uma instância
   DataTable.
2. Em “Campos-chave”, adicione pelo menos um campo, p. ex. nome `code`, tipo String.
3. Em “Campos de dados”, adicione outros campos, p. ex. `text`, tipo String, exibição em
   várias linhas.
4. Aplique. Exiba a instância como cartão na visualização.
5. Crie um registro com “Novo” e salve.

## 3. Campos

A configuração tem duas listas:

- Os **campos-chave** identificam um registro. A ordem deles é a ordem na chave; dois
  registros não podem ter a mesma chave.
- Os **campos de dados** contêm os demais valores.

Cada campo tem um ID fixo (`f1`, `f2`, …), atribuído automaticamente, que não pode ser
alterado. Os registros guardam seus valores com esse ID; por isso, um campo pode ser
renomeado sem perda de dados.

### Configurações gerais

| Configuração | Significado |
|---|---|
| Nome | Nome técnico para o título do registro, a ordenação e as funções de script. Começa com uma letra; são permitidos letras, dígitos, `_` e `-`. Deve ser único. |
| Tipo | String, Integer, Float ou Boolean |
| Obrigatório | Somente campos de dados: o campo não pode ficar vazio. Campos-chave são sempre obrigatórios. |
| Valor padrão | Valor de um novo registro. Boolean: `true`/`false` (também `1`/`0`, `yes`/`no`, `on`/`off`). |
| Rótulo | Texto no cartão. Vazio: o nome. |
| Formulário de edição | Somente campos de dados: “Editável”, “Somente leitura” ou “Oculto”. Campos somente leitura e ocultos destinam-se a valores definidos por um script, p. ex. estatísticas ou valores gerados; o cartão mostra um campo somente leitura, mas não o altera, e um campo oculto não aparece no registro (ainda pode ser uma coluna da lista). Ao salvar pelo cartão, o valor armazenado desses campos é mantido; novos registros criados no cartão recebem o valor padrão, e “Obrigatório” não é verificado nesse caso. |
| Aba | Somente campos de dados: campos com a mesma aba são exibidos juntos. |
| Linha separadora acima | Somente campos de dados: linha acima do campo |
| Na lista | O campo é uma coluna da lista. Sem nenhum campo de lista, são exibidos os campos-chave. |
| Título da coluna na lista | Título mais curto para a coluna da lista. Vazio: o rótulo. |

### Configurações que dependem do tipo

O diálogo de edição mostra apenas as configurações que se aplicam ao tipo do campo; uma
mudança de tipo, exibição ou opções no diálogo as ajusta:

| Configuração | Aplica-se a |
|---|---|
| Exibição | String: uma linha, várias linhas ou data. Integer: número, data, hora ou data e hora |
| Linhas | Campos de dados, String de várias linhas: altura inicial |
| Opções | String (uma linha), Integer (número), Boolean: transforma o campo em seleção |
| Mínimo, máximo | Float, Integer (número) sem opções |
| Casas decimais | Float |
| Prefixo, sufixo | Integer (número), Float, p. ex. `CHF` ou `%` |
| Chave diferencia maiúsculas e minúsculas | Campos-chave do tipo String |
| Filtro na lista | Campos com opções e campos Boolean |

As opções são inseridas como `valor=Rótulo; valor2=Rótulo 2` ou uma por linha. Sem `=`, o
valor e o rótulo são iguais. Os valores devem corresponder ao tipo, p. ex.
`1=Baixo; 2=Alto` para um Integer ou `true=Concluído; false=Aberto` para um Boolean.

Um Integer exibido como data, hora ou data e hora contém um timestamp Unix em segundos
(p. ex. `time()`), como os perfis do Symcon `~UnixTimestamp…`. O cartão o exibe e o
recebe no horário local do dispositivo. “Data” armazena meia-noite; “Hora” mantém a data
do valor anterior, e um novo valor recebe a data de hoje. A ordenação segue o timestamp. O
valor padrão e as funções de script aceitam, além do número, textos como `2026-12-24`,
`24.12.2026 18:30` ou `18:30` (hoje).

Apenas um campo pode ser o filtro. Campos Boolean sem opções são filtrados por sim/não.

Por padrão, chaves String não diferenciam maiúsculas de minúsculas: `Paris` e `paris` são
a mesma chave.

Para mover um campo entre campos-chave e campos de dados, exclua-o em uma lista e
adicione-o com o mesmo nome na outra. Seus valores são mantidos.

## 4. Título do registro e ordenação

**Título do registro:** o título de um registro no cartão, na confirmação de exclusão e em
“Cópia de …”. Os campos são inseridos com `{name}`, por exemplo
`{lastname} {firstname} ({customer-no})`. Marcadores desconhecidos aparecem como texto;
assim, um erro de digitação fica visível. Vazio: os valores dos campos-chave, separados
por “ · ”.

**Ordenação:** a ordem da lista no cartão; ela não afeta os dados armazenados nem as
funções de script. Nomes de campos separados por vírgulas, p. ex. `city, lastname`. Um `-`
antes do nome ordena de forma decrescente: `-date, vehicle`. Todos os campos são
permitidos. Os campos-chave não mencionados são acrescentados em ordem crescente; assim, a
ordem é sempre inequívoca. Vazio: os campos-chave, em ordem crescente. Um nome
desconhecido coloca a instância em estado de erro.

No cartão, um clique no cabeçalho de uma coluna ordena por essa coluna até que o cartão
seja recarregado.

## 5. Cartão

O layout acompanha o tamanho do cartão:

| Tamanho | Exibição |
|---|---|
| Grande | Lista e registro lado a lado |
| Médio | Lista ou registro, com “‹” para voltar à lista |
| Pequeno | Título, número de registros e, se houver um campo de filtro, a quantidade por valor |

Funções:

- Pesquisa nas colunas da lista e em todos os campos de texto que não estejam ocultos.
- A lista mostra inicialmente 200 linhas; “Mostrar mais 200” acrescenta outras.
- Filtro pelo campo de filtro. “Novo” assume o valor de filtro selecionado.
- Novo, copiar, excluir; registro anterior e próximo dentro da lista atual.
- Salvar com “Salvar” ou Ctrl+S / Cmd+S. Dados não salvos não são descartados sem
  confirmação.

Vários clientes podem editar ao mesmo tempo. Cada registro salvo tem uma revisão. Se um
registro tiver sido alterado ou excluído por outro cliente nesse meio-tempo, nada é
sobrescrito sem aviso: o cartão oferece as opções de recarregar, sobrescrever ou criar o
registro novamente. Se um script alterar apenas campos somente leitura ou ocultos, isso não
é um conflito: o cartão assume os novos valores e mantém os dados inseridos nos campos
editáveis.

O cartão usa as cores da visualização, inclusive no modo escuro. Os textos seguem o idioma
do IP-Symcon (inglês, alemão, francês, português do Brasil). Números e datas são exibidos
no formato do sistema em que o cartão é mostrado. Os rótulos das opções são dados do
usuário e aparecem como foram inseridos.

## 6. Alterar a definição dos campos

Quando a definição dos campos é aplicada, os registros existentes são convertidos:

- Uma mudança de tipo converte os valores, p. ex. de Integer para String.
- Novos campos recebem o valor padrão.

A alteração é recusada se um valor não puder ser convertido, se um campo-chave ficar vazio
ou se dois registros receberem a mesma chave. A instância mostra então o status 203 e o
motivo na parte superior do formulário de configuração; os dados permanecem inalterados.
Corrija a definição, p. ex. com um valor padrão para um novo campo-chave.

| Status | Significado |
|---|---|
| 102 | Ativo |
| 201 | A definição dos campos é inválida (o motivo aparece no formulário) |
| 202 | Nenhum campo definido ainda |
| 203 | Os dados não correspondem à nova definição dos campos |
| 204 | O armazenamento de dados (objeto de mídia) está ausente, ilegível ou sem permissão de gravação |

## 7. Funções de script

Todas as funções retornam um array com pelo menos `Status` e `Message`. `Status === 0`
significa sucesso; caso contrário, `Message` informa o motivo. Os campos são indicados
pelo nome (maiúsculas e minúsculas não fazem diferença). Os valores são verificados e
convertidos como no cartão: tipo, obrigatório, mínimo/máximo e opções.

```php
$r = DATAT_AddRecord($id, ['customer-no' => 1042, 'name' => 'Muster', 'city' => 'ZH']);
$key = $r['Key'];

$r = DATAT_GetRecord($id, ['customer-no' => 1042]);
if ($r['Status'] === 0) {
    $record = $r['Record'];          // ['customer-no' => 1042, 'name' => 'Muster', ...]
}

$r = DATAT_ModifyRecord($id, ['customer-no' => 1042, 'city' => 'BE']);
$r = DATAT_ModifyRecord($id, ['customer-no' => 1043], $key);   // alterar a chave
$r = DATAT_DeleteRecord($id, ['customer-no' => 1043]);
```

| Função | Resultado |
|---|---|
| `DATAT_GetRecord($id, $KeyValues)` | `Key`, `Record` (`false` se não for encontrado) |
| `DATAT_AddRecord($id, $Record)` | `Key`. Campos não informados recebem o valor padrão. |
| `DATAT_ModifyRecord($id, $Changes, $OriginalKey = '')` | `Key` (a nova). Somente os campos informados são alterados. |
| `DATAT_DeleteRecord($id, $KeyValues)` | – |
| `DATAT_Export($id)` | `Records`: chave interna => registro |
| `DATAT_Import($id, $Records)` | `Added`, `Updated`, `Unchanged` |

`ModifyRecord()` encontra o registro por `$OriginalKey`, a chave interna obtida de `Key`,
ou, se estiver vazio, pelos campos-chave em `$Changes`. Com `$OriginalKey`, os campos-chave
também podem ser alterados.

`Export()` sempre retorna todos os registros, independentemente de um filtro no cartão. Os
valores têm o tipo do campo; datas de campos String são strings `YYYY-MM-DD`, data e hora de
campos Integer são timestamps Unix, e números vazios são `null`.

`Import()` é uma mesclagem atômica: novos registros são adicionados, registros existentes
com a mesma chave recebem os campos informados e registros idênticos permanecem
inalterados. Registros que não constam na importação nunca são excluídos. Se um registro
for inválido, nada é importado e `Message` indica qual é. Os `Records` de `DATAT_Export()`
podem ser importados diretamente, desde que os nomes dos campos coincidam.

Cada alteração aparece imediatamente em todos os cartões abertos.

| Status | Significado |
|---:|---|
| 0 | OK |
| 1 | Configuração inválida |
| 2 | Campo-chave ausente ou vazio |
| 3 | Valor inválido (tipo, intervalo ou opção) |
| 4 | Registro não encontrado |
| 5 | A chave já existe |
| 6 | Campo desconhecido |
| 7 | Campo obrigatório vazio |
| 10 | Armazenamento de dados bloqueado |
| 11 | Armazenamento de dados ilegível ou sem permissão de gravação |
| 12 | Dados de importação inválidos |
| 13 | Chave duplicada na importação |

A variável Integer `DataRevision` abaixo da instância aumenta em um sempre que os dados
armazenados mudam, seja pelo cartão, por um script ou por uma alteração da definição dos
campos. Um evento nessa variável reage a cada alteração.

## 8. Limites

Os registros são armazenados como um texto JSON em um objeto de mídia oculto abaixo da
instância, no arquivo `media/DataTable_<InstanceID>_<MediaID>.json`. Cada salvamento o
grava por completo, e o cartão recebe a tabela inteira (em partes, porque o Symcon limita
uma única mensagem do cartão a 1 MB). Vários milhares de registros funcionam bem; o limite
prático depende do tamanho dos registros e do dispositivo que exibe o cartão. O DataTable
não substitui um banco de dados.

**Objeto de mídia:** não o exclua, mova nem edite manualmente. Se ele estiver ausente ou
danificado, a instância mostra o status 204 e recusa qualquer alteração, em vez de
continuar com uma tabela vazia. Um backup também precisa incluir o diretório `media`.

**Atualização do build 3 ou anterior:** os registros são transferidos automaticamente para
o objeto de mídia. Se isso falhar, eles permanecem inalterados na instância (status 204), e
a próxima aplicação da configuração tenta novamente. Um build anterior não mostra mais os
dados após a atualização; por isso, faça um backup antes.

**Copiar uma instância:** a cópia recebe seu próprio objeto de mídia com seu próprio
arquivo e contém todos os registros do original. Depois disso, as duas instâncias são
independentes uma da outra.

**Excluir uma instância:** o Symcon move o arquivo com os registros para o diretório
`deleted`.

## 9. Apoio

Este módulo é gratuito. Se quiser apoiar o autor, você pode fazer uma doação pelo PayPal
para ueli.schweizer@cassanis.fr

## 10. Histórico de versões

**1.2 Build 6:** Textos e documentação em francês e português do Brasil.

**1.2 Build 5:** A instância não aplica mais sua configuração de forma aninhada
(`IPS_ApplyChanges` dentro de `ApplyChanges`), o que as novas versões do Symcon recusam.

**1.2 Build 4:** Os registros agora são armazenados em um objeto de mídia em vez da
instância; os existentes são transferidos automaticamente. Um armazenamento ilegível é
informado e nunca é sobrescrito. Faça um backup antes da atualização (consulte
[Limites](#8-limites)).

**1.2 Build 3:** Campos Integer podem ser exibidos e editados como data, hora ou data e
hora (timestamp Unix).

**1.2 Build 2:** Primeira publicação.
