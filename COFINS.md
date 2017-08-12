**Para calcular o COFINS é preciso apenas instanciar as seguintes classes.**

***
ITributavel tributos = new ITributavel();

tributos.setQuantidadeProduto(BigDecimal.ONE);

tributos.setPercentualCofins(BigDecimal.valueOf(0.65));

tributos.setValorProduto(BigDecimal.valueOf(1000));
        
        
CalcTributacao calcular = new CalcTributacao(tributos);
        
IResultadoCalculoCofins resultado = calcular.calcularCofins();

BigDecimal baseCalculo = resultado.getBaseCalculo();

BigDecimal valor = resultado.getValor();
 
        
      