Casos de Teste

Módulo (M); Descrição (D); Roteiro (R); Resultado esperado (S)

Status: pronto para execução do teste (P) ; aguardar implementação (W)

*****1. (P)*****

(M): Inclusão de cidades (br.mt.web.jsf.JsfCidade e index.xhtml[classe java ou site])

(D): Verificar se o sistema está incluindo corretamente cidades

(R1): O usuário deve informar um código válido e um nome de cidade válida

(S1): O sistema deve apresentar uma nova lista de cidades com sua cidade inclusa

(R2): O usuário deve informar um código já existente e um nome de cidade válida

(S2): O sistema deve apresentar uma nova lista de cidades sem sua cidade inclusa

*****2.(W)*****

(M): Verificar distancia entre cidades (br.mt.web.jsf.JsfCidade)

(D): Verificar se o sistema está calculando corretamente a distancia. Iniciar as tabelas com o script de população

(R1): O usuário deve informar dois códigos válidos de uma cidade (7 e 11, 12 e 15, 27 e 32)

(S1): O sistema deve apresentar a distancia entre as cidades 20km, 12km e 30km

