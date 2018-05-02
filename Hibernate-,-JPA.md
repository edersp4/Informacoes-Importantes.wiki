[Como Usar o like case insensitive no Critéria](#como-usar-o-like-case-insensitive-no-critéria)


### Como usar o criteria

```java

List<Predicate> predicates = new ArrayList<>();

		// Criteria
		CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();

		// query
		CriteriaQuery<Conta> query = criteriaBuilder.createQuery(Conta.class);

		// select from
		Root<Conta> root = query.from(Conta.class);

		// codigo Numero do Produto IN()
		if (parametros.getListProdutos() != null && !parametros.getListProdutos().isEmpty()) {
			Expression<Long> propriedadePath = root.<Long>get(Conta_.numero);
			predicates.add(propriedadePath.in(parametros.getListProdutos()));
		}

		// codigo Numero Perfil IN()
		if (parametros.getListNumeroPerfil() != null && !parametros.getListNumeroPerfil().isEmpty()) {
			Expression<Long> perfilPath = root.<PerfilInvestidor>get(Conta_.perfilInvestidor)
					.<Long>get(PerfilInvestidor_.id);
			predicates.add(perfilPath.in(parametros.getListNumeroPerfil()));
		}

		// Descricao nome do fundo like
		if (parametros.getDescricaoFundo() != null) {
			Path<String> pathNome = root.<String>get(Conta_.nome);
			predicates.add(criteriaBuilder.like(pathNome, "%" + parametros.getDescricaoFundo() + "%"));
		}

		// aplicacao Inicial <=
		if (parametros.getValorAplicacaoInicialMinima() != null) {
			Path<BigDecimal> pathValorInicial = root.<BigDecimal>get(Conta_.valorMinimoAplicacaoInicial);
			predicates.add(criteriaBuilder.le(pathValorInicial, parametros.getValorAplicacaoInicialMinima()));
		}

		// busca pelo nomes do tipo da conta
		if (parametros.getNomeTipoConta() != null && !parametros.getNomeTipoConta().isEmpty()) {
			SetJoin<Conta, TipoConta> joinTipoConta = root.join(Conta_.tipoConta);
			Expression<String> joinPath = joinTipoConta.get(TipoConta_.nome);
			predicates.add(joinPath.in(parametros.getNomeTipoConta()));
		}

		// codigo Numero Classe Fundo IN()
		if (parametros.getListClasseFundo() != null && !parametros.getListClasseFundo().isEmpty()) {
			Expression<Long> perfilPath = root.<SubClasseFundo>get(Conta_.subClasseFundo)
					.<ClasseFundo>get(SubClasseFundo_.classe).<Long>get(ClasseFundo_.id);
			predicates.add(perfilPath.in(parametros.getListClasseFundo()));
		}

		if (parametros.getParametroSaida().contains(ParametrosFundo.DESCRICAO_CONTA_DETALHADA)) {
			root.fetch(Conta_.tipoConta);
		}

		if (parametros.getParametroSaida().contains(ParametrosFundo.SUBCLASSE_FUNDO)) {
			root.fetch(Conta_.subClasseFundo);
		}

		query.where(predicates.toArray(new Predicate[0]));
		TypedQuery<Conta> typedQuery = entityManager.createQuery(query);
		Set<Conta> list = new HashSet<Conta>(typedQuery.getResultList());
```

### Como Usar o like case insensitive no Critéria


```java
predicates.add(criteriaBuilder.like(criteriaBuilder.lower(pathNome)  , "%" + pametros.getDescricaoFundo().toLowerCase() + "%"));
```
