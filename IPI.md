**Para calcular o IPI é preciso apenas instanciar as seguintes classes.**

***
ITributavel tributos = new ITributavel();

tributos.setValorProduto(BigDecimal.valueOf(1000));

tributos.setQuantidadeProduto(BigDecimal.ONE);

tributos.setPercentualIpi(BigDecimal.valueOf(17));

IResultadoCalculoIpi result = calcular.calcularIpi();

BigDecimal valor = result.getValor();

BigDecimal baseCalculo = result.getBaseCalculo();