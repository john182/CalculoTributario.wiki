****************Para calcular o PIS é preciso apenas instanciar as seguintes classes.****************

ITributavel tributos = new ITributavel();

tributos.setQuantidadeProduto(BigDecimal.ONE);

tributos.setPercentualCofins(BigDecimal.valueOf(1.65));

tributos.setValorProduto(BigDecimal.valueOf(1000));

CalcTributacao calcular = new CalcTributacao(tributos);

IResultadoCalculoPis resultado = calcular.calcularPis();

BigDecimal baseCalculo = resultado.getBaseCalculo();

BigDecimal valor = resultado.getValor();

BigDecimal baseCalculoTest = BigDecimal.valueOf(1000);

BigDecimal valorTest = BigDecimal.valueOf(16.50).setScale(2);

`
