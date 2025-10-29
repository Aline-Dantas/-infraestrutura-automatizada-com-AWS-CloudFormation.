# -infraestrutura-automatizada-com-AWS-CloudFormation.
Minha experiência com infraestrutura automatizada
 Falando sobre minha experiência com CloudFormation...

No começo achei que seria mais uma ferramenta complexa da AWS, daquelas que exigem semanas para entender. Mas resolvi tentar com uma abordagem bem simples: tentar entender o máximo possível.
Comecei criando apenas uma VPC básica. Foi quando percebi que a sintaxe é mais intuitiva do que imaginei. Você basicamente dá um nome para o que quer criar, diz o tipo e descreve como quer que seja. Parece mais complicado do que realmente é.

Tive alguns problemas no caminho, claro. Esquecer espaços no YAML foi o mais comum. Um espaço a menos e tudo para de funcionar. Também demorei para entender que preciso usar o !Ref para conectar os recursos - não basta só usar o nome que dei anteriormente.

O que mais me surpreendeu foi o processo de deletar tudo com um comando. Clicar "delete stack" e ver a AWS removendo todos os recursos automaticamente é bem satisfatório. E poder recriar o mesmo ambiente em minutos, sempre idêntico, mostra o real valor da ferramenta.

Agora entendo por que tantas pessoas recomendam aprender CloudFormation. No início parece assustador, mas quando você percebe que pode versionar sua infraestrutura, replicar ambientes e documentar tudo através dos templates, faz todo sentido.

Estou pensando no próximo passo, talvez adicionar uma instância EC2 simples ou um load balancer. O importante é continuar evoluindo gradualmente, sem pressa.
