# Componentes

Componentes reutilizáveis da interface e como usar cada um. Todos ficam em `src/components/`. A pasta `src/components/ui/` traz componentes base; as telas usam deles o `Button`, o `Popover` (Radix) e o `Toaster` (Sonner).

## Kit de página (`page-kit.tsx`)

Peças visuais usadas em quase todas as telas.

| Componente | Para que serve | Propriedades principais |
|---|---|---|
| `PageHeader` | Título da tela, descrição e botão de ação. No celular o botão fica ao lado do título. | `eyebrow`, `title`, `description`, `mobileDescription`, `action`, `onAction`, `actionIcon`, `aside` |
| `Section` | Cartão (`surface`) com título pequeno em maiúsculas. | `title`, `action`, `children` |
| `StatCard` | Cartão de indicador. | `label`, `value`, `detail`, `icon`, `tone` |
| `StatusBadge` | Selo colorido de status. Verde: Confirmada, Realizada, Ativo. Azul: Agendada, Aguardando, Pendente. Vermelho: Não compareceu. Cinza: Cancelada, Inativo. | `status` |
| `EmptyHint` | Caixa tracejada para listas vazias. | `children` |
| `SearchInput` | Campo de busca com ícone. | `placeholder`, `value`, `onChange(texto)` |
| `Toolbar` | Busca + filtro + botão Exportar. | `placeholder`, `value`, `onChange`, `exportAction`, `filter` |
| `Field` | Campo com rótulo. Com `type="date"` vira `DatePicker`; com `type="date" typed` vira `DateInput` (digitável); com `type="time"` vira lista de horários de 06:00 a 22:00, de 30 em 30 minutos. | todas as do `<input>`, mais `label`, `typed` |
| `SelectField` | Lista de seleção com rótulo (usa `SiteSelect`). | `label`, `options: {value, label}[]` e as do `<select>` |
| `TextareaField` | Área de texto com rótulo. | `label` e as do `<textarea>` |
| `Toggle` | Caixa de seleção com título e descrição. | `label`, `description`, `checked`, `onChange` |
| `Modal` | Janela sobre a página, com fundo escurecido e botão Fechar. | `open`, `title`, `description`, `onClose`, `children` |

Exemplo:

```tsx
import { Field, Modal, PageHeader, SelectField } from "@/components/page-kit";

<PageHeader eyebrow="Cadastros" title="Pacientes" description="..." action="Novo paciente" onAction={() => setOpen(true)} />

<Modal open={open} title="Novo paciente" onClose={() => setOpen(false)}>
  <form onSubmit={salvar}>
    <Field label="Nome completo" name="name" required />
    <Field label="Data de nascimento" name="birthDate" type="date" typed max={isoDate(0)} />
    <SelectField label="Convênio" name="insurance" options={[{ value: "Particular", label: "Particular" }]} />
  </form>
</Modal>
```

`Modal` tem `role="dialog"` e `aria-modal="true"`; clicar fora fecha. Ele não renderiza nada quando `open` é falso.

## Datas (`date-picker.tsx`)

### `DatePicker`
Botão que abre um calendário do site (no lugar do calendário nativo do navegador). Indicado para datas próximas, como filtros de agenda.

- Controlado (`value` + `onChange(iso)`) ou não controlado (`defaultValue`).
- `min` e `max` em `AAAA-MM-DD` desativam os dias fora do intervalo.
- Com `name`, cria um campo escondido para o formulário receber a data.
- Rodapé com **Limpar** (quando não é obrigatório) e **Hoje**.
- O calendário tem seletor de mês e de ano (de 105 anos atrás até 5 à frente).
- `children(label)` permite desenhar um botão próprio:

```tsx
<DatePicker value={date} required onChange={setDate} aria-label="Data">
  {(label) => <span>{label}</span>}
</DatePicker>
```

### `DateInput`
Campo em que se **digita** a data (`dd/mm/aaaa`) ou se escolhe no calendário. Indicado para datas distantes, como nascimento e validade da carteirinha.

- As barras entram sozinhas enquanto se digita (`12041992` → `12/04/1992`).
- Validação com a mensagem do próprio navegador: "Digite a data completa no formato dd/mm/aaaa.", "Essa data não existe. Confira o dia e o mês." ou fora do `min`/`max`.
- O formulário recebe a data em `AAAA-MM-DD` por um campo escondido com o `name` informado.

```tsx
<DateInput name="birthDate" required max={isoDate(0)} className="h-10 w-full rounded-lg ..." aria-label="Data de nascimento" />
```

Nos formulários, o jeito mais simples é `<Field type="date" typed ... />`.

## Lista de seleção (`site-select.tsx`)

`SiteSelect` substitui o `<select>` nativo por uma lista no estilo do site, com a **mesma API** (`value`, `defaultValue`, `onChange(event)`, `name`, `required`, `disabled`) e `<option>` como filhos.

- A lista abre num `Popover`, marca a opção atual e navega com as setas do teclado.
- O botão tem `aria-haspopup="listbox"`; a lista usa `role="listbox"` e `role="option"` com `aria-selected`.
- Com `name`, um campo escondido envia o valor no formulário.
- `chevron={false}` esconde a seta quando o layout já tem um ícone.

```tsx
<SiteSelect name="insurance" value={plano} onChange={(event) => setPlano(event.target.value)}>
  {planos.map((nome) => <option key={nome} value={nome}>{nome}</option>)}
</SiteSelect>
```

## Carteirinha do convênio (`insurance-card-fields.tsx`)

`InsuranceCardFields` desenha os campos da carteirinha **só quando o convênio não é Particular**: número, plano e validade, todos obrigatórios. Cada formulário decide como desenhar o campo pela função `renderField`.

```tsx
<InsuranceCardFields
  insurance={convenio}
  card={convenio === paciente.insurance ? paciente.card : undefined}
  renderField={(field) => <Field key={`${convenio}-${field.name}`} {...field} />}
/>
```

- Os nomes dos campos são `cardNumber`, `cardPlan` e `cardValidUntil`; a validade vem com `typed: true` (digitável) e `min` de cerca de 10 anos atrás.
- No envio, leia os valores com `cardFromForm(formData, convenio)` (de `clinic-data.ts`), que devolve a carteirinha vazia para Particular.
- Use a `key` com o nome do convênio para que os campos voltem vazios ao trocar de convênio.

Usado no cadastro da tela de acesso, em Meu perfil do paciente e no cadastro de pacientes da recepção.

## Formulário de agendamento (`appointment-form.tsx`)

`AppointmentForm` é o agendamento feito pela equipe.

| Propriedade | Uso |
|---|---|
| `defaults` | Valores iniciais: `cpf`, `specialty`, `professionalId`, `date`, `time` (ex.: clique num horário vago da agenda). |
| `fixedPatientId` | Agenda para um paciente fixo, sem pedir o CPF. |
| `channel` | Canal gravado na consulta (padrão `"Recepção"`). |
| `onDone` | Chamado depois de agendar (normalmente fecha o modal). |

Faz a busca pelo CPF, mostra o mini calendário e os horários livres, a elegibilidade e as observações. Usa `createAppointment`, `availableSlots` e `checkEligibility` do `useClinic()`.

## Mini calendário (`mini-calendar.tsx`)

- `MiniCalendar({ value, onChange, slotsFor })`: calendário mensal em que dias com vaga (`slotsFor(dia) > 0`) ficam destacados com um ponto; dias passados e sem vaga ficam desativados.
- `SlotPicker({ slots, value, onChange })`: botões de horário.

## Modais de consulta (`clinic-pages.tsx`)

- `ManageModal({ appointment, onClose })`: **Gerenciar consulta** da recepção, com os botões que mudam conforme o momento da consulta. Sempre mostra a versão mais recente da consulta, mesmo com o modal aberto. Detalhes em [Telas da recepção](Telas-da-Recepcao#gerenciar-consulta-modal-usado-em-várias-telas).
- `RescheduleModal({ appointment, onClose })`: nova data e horário livre do mesmo médico. Usado pelo paciente e pela recepção.

## Modal de pagamento (`PaymentModal`)

`PaymentModal({ appointment, onClose })`, em `payment-modal.tsx`. Abre quando `appointment` não é nulo.

1. Mostra o resumo: consulta, profissional, data e valor.
2. Pergunta à API se o Stripe está ativo (`onlinePayment()`).
3. **Com Stripe**: abre a sessão (`startCheckout`), carrega o Stripe com a chave pública devolvida pela API (`loadStripe`) e monta o Checkout embutido dentro do modal. Ao concluir, confere o pagamento (`verifyPayment`) até 5 vezes, a cada 2,5 s.
4. **Sem Stripe**: formulário simulado (Pix ou cartão); os dados do cartão não são enviados nem guardados.
5. Estados: carregando, pronto, aguardando confirmação (Pix/boleto), erro e comprovante.

A chave pública do Stripe vem da API; **a interface não tem variável de ambiente do Stripe**.

## Cabeçalho e moldura

| Componente | Arquivo | Resumo |
|---|---|---|
| `AppShell` | `app-shell.tsx` | Moldura das páginas logadas. Veja [Arquitetura](Arquitetura#moldura-das-páginas-appshell). |
| `HeaderSearch` | `header-search.tsx` | Busca do cabeçalho (abaixo). |
| `AccountModal` | `account-modal.tsx` | "Minha conta": nome, telefone e troca de senha (senha atual, nova e confirmação, 6+ caracteres). |
| `InfoLinks` | `info-links.tsx` | Links do rodapé que abrem Privacidade, Termos de Uso e Suporte (telefone e e-mail da clínica). |
| `LoadingScreen` | `loading-screen.tsx` | Tela de carregamento com a logo (`role="status"`). |
| `showWelcomeToast(perfil)` | `welcome-toast.tsx` | Aviso "Bem-vindo(a), nome!" logo após o login. |

### Busca do cabeçalho (`HeaderSearch`)

Aparece a partir de 1024 px. Procura a partir de 2 letras, sem diferenciar acentos, e mostra até 8 resultados. **Enter** abre o primeiro e **Esc** fecha.

| Perfil | Procura em | Abre |
|---|---|---|
| Recepção | pacientes (nome, CPF, telefone), médicos, especialidades | Pacientes, Médicos ou Consultas, já filtrados |
| Administrador | médicos (nome, especialidade, CRM), usuários e pacientes, especialidades | Médicos, Usuários ou Especialidades |
| Médico | os próprios pacientes | Meus pacientes |
| Paciente | as próprias consultas, especialidades e médicos | Início ou Agendar consulta (com a especialidade escolhida) |

O texto chega à tela de destino por `handOffSearch(rota, texto)` e é lido uma vez com `takeSearch(rota)` (`src/lib/search-handoff.ts`).

## Utilitários

| Função | Arquivo | Uso |
|---|---|---|
| `maskCpf`, `isValidCpf`, `maskPhone` | `lib/cpf.ts` | Máscaras e validação do CPF pelos dígitos verificadores. |
| `downloadCsv(nome, cabeçalho, linhas)` | `lib/export.ts` | Planilha CSV com `;` e BOM (acentos corretos no Excel). |
| `printDocument({ clinic, title, body, footer })` | `lib/export.ts` | Abre o documento numa janela e chama a impressão; devolve `false` se o navegador bloquear o pop-up. |
| `formatDate`, `relativeDay`, `weekdayName`, `formatMoney` | `lib/clinic-data.ts` | Formatação em português (dd/mm/aaaa, Hoje/Amanhã, dia da semana, R$). |
| `useIsMobile()` | `hooks/use-mobile.tsx` | Verdadeiro abaixo de 768 px. |
