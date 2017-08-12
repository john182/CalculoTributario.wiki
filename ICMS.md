**Para calcular o COFINS é preciso apenas instanciar as seguintes classes.**

***
ITributavel tributos = new ITributavel();

tributos.setValorProduto(BigDecimal.valueOf(1000));

tributos.setQuantidadeProduto(BigDecimal.ONE);

tributos.setPercentualIcms(BigDecimal.valueOf(17));

IResultadoCalculoIcms result = calcular.calcularIcms();

BigDecimal valor = result.getValor();

BigDecimal baseCalculo = result.getBaseCalculo();