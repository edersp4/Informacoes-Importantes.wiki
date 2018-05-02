### Como fazer case insensitive no Oracle

```sql
select nome from usuario
where lower( nome) like '%' || lower('Fulano') || '%'; 
```