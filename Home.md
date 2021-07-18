
Os padrões default são super importantes para a boa funcionalidade do site eles são usados na aplicação de veiculo e Vaga

**Usando o padrão default!**

```sql


ALTER TABLE [dbo].[Vehicle] ADD  DEFAULT ((0)) FOR [Status]
GO

ALTER TABLE [dbo].[Vacancy] ADD  DEFAULT ((0)) FOR [Status]
GO
```