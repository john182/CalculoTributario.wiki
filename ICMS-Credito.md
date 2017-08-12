**Para calcular o IMCS com credito é preciso apenas instanciar as seguintes classes.**

***
ITributavel tributos = new ITributavel();

tributos.setValorProduto(BigDecimal.valueOf(1000));

tributos.setQuantidadeProduto(BigDecimal.ONE);

tributos.setPercentualCredito(BigDecimal.valueOf(17));

IResultadoCalculoCredito result = calcular.calcularIcmsCredito();

BigDecimal valor = result.getValor();

BigDecimal baseCalculo = result.getBaseCalculo();