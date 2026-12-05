| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Por que sistemas legados raramente morrem

_Sistemas legados não carregam apenas código antigo. Eles carregam décadas de conhecimento que talvez as empresas já não sejam capazes de reconstruir._

**Resumo:** Defendo que sistemas legados raramente sobrevivem apenas por custo, risco ou dificuldade técnica, mas porque acumulam conhecimento de negócio que a empresa muitas vezes já não consegue reconstruir. A IA pode acelerar essa descoberta ao analisar código, dados e dependências, mas também pode criar uma falsa sensação de compreensão ao transformar inferências em explicações convincentes. Por isso, defendo uma modernização baseada em múltiplas evidências e experimentação controlada, usando a IA para investigar, não simplesmente para reescrever. Antes de substituir um legado, precisamos provar que entendemos tudo aquilo que ele sabe e que ainda importa.

------------------------------------------------------------------------

Todo desenvolvedor mais experiente já encontrou um sistema que parecia ter saído de um museu. Uma aplicação construída em uma tecnologia que já não é ensinada, com código que ninguém gostaria de escrever hoje, documentação incompleta e nomes de variáveis que parecem ter sido escolhidos por alguém que deixou a empresa há vinte anos. Ainda assim, aquele sistema está em produção. E não apenas está em produção, como continua sendo responsável por alguma parte importante do negócio.

Existe uma espécie de respeito involuntário por esses sistemas. Desenvolvedores mais experientes aprendem rapidamente que algumas partes da arquitetura devem ser tratadas com cuidado. Não necessariamente porque são tecnicamente complexas, mas porque ninguém sabe exatamente o que vai acontecer quando alguém mexer nelas. Uma alteração aparentemente pequena pode produzir um efeito em algum processo que roda de madrugada, quebrar uma integração que ninguém lembrava que existia ou alterar um comportamento que algum cliente utiliza há anos.

É comum encontrar sistemas assim em COBOL, mainframes e tecnologias que deveriam ter desaparecido há muito tempo. E, diante deles, surge quase sempre a mesma pergunta: por que ninguém simplesmente substitui isso?

A resposta parece óbvia. Porque funciona. Porque é caro. Porque é crítico. Porque ninguém quer assumir o risco de migrar um sistema que processa operações importantes da empresa. Porque, depois de tantos anos, ele está conectado a uma quantidade desconhecida de outros sistemas e qualquer mudança pode produzir consequências difíceis de prever.

Tudo isso é verdade. Mas existe algo curioso nessa explicação. Se o problema fosse apenas custo e risco, eventualmente deveria ser possível fazer as contas, aprovar o investimento e executar a migração. Na prática, existem sistemas que permanecem intocados durante décadas, mesmo quando a empresa reconhece que gostaria de substituí-los.

## O problema não é apenas o código

Quando uma empresa decide substituir um sistema relativamente moderno, normalmente existe algum lugar onde estão os requisitos. Existem documentos, histórias de usuário, diagramas, contratos de API, testes automatizados, registros das decisões de arquitetura e, principalmente, pessoas que participaram da construção e conseguem explicar por que determinadas decisões foram tomadas. Mesmo quando a documentação não é perfeita, geralmente existe uma combinação de fontes capaz de reconstruir o que o sistema deveria fazer. Em um sistema que existe há vinte ou trinta anos, essa realidade pode ser completamente diferente.

Ao longo das décadas, regras foram adicionadas diretamente no código, exceções foram criadas para atender clientes específicos, produtos foram lançados e posteriormente descontinuados, regulamentações mudaram, processos foram adaptados e sistemas externos foram integrados. Desenvolvedores foram embora, equipes foram reorganizadas, fornecedores foram trocados e parte do contexto simplesmente desapareceu. A documentação envelheceu, ficou incompleta ou nunca foi atualizada. O código, por outro lado, continuou executando. E isso cria uma situação curiosa: a empresa pode não saber mais quais são todos os requisitos do próprio sistema, mas sabe que não pode simplesmente desligá-lo.

É importante também não confundir sistema legado com tecnologia antiga. Um legado pode estar rodando em um mainframe há quarenta anos, mas também pode ser uma aplicação Java, .NET ou PHP construída há quinze anos e que foi crescendo sem uma arquitetura clara. Pode ser um monólito que recebeu dezenas de funcionalidades ao longo do tempo, um conjunto de serviços criados por equipes diferentes ou simplesmente aquele código macarrônico escrito por um desenvolvedor que deixou a empresa há muito tempo. O que caracteriza o legado não é necessariamente a linguagem ou a idade da tecnologia, mas o acúmulo de dependências, decisões e conhecimento que torna difícil alterar ou substituir o sistema com segurança.

O ponto mais difícil aparece quando percebemos que parte desse conhecimento pode não existir mais fora do próprio sistema. Imagine uma instituição financeira com uma aplicação responsável por calcular determinadas condições de uma operação. Ao decidir substituí-la, alguém inevitavelmente fará a pergunta mais importante: quais são as regras que o novo sistema precisa implementar? Em uma situação ideal, a resposta estaria em uma especificação atualizada. Em muitos sistemas legados, a resposta pode ser muito menos confortável: descubra no código antigo.

Isso parece absurdo, mas é bastante plausível em sistemas que evoluíram durante décadas. Uma condição aparentemente sem sentido pode existir para tratar um contrato firmado vinte anos atrás. Um campo aparentemente inútil pode alimentar um processo executado uma vez por mês. Uma tabela pode conter códigos cujo significado ninguém mais sabe explicar, mas que continuam sendo consumidos por outros sistemas. Uma validação aparentemente redundante pode existir porque sua remoção já causou algum problema no passado. Em algum momento, alguém tomou uma decisão, transformou essa decisão em código e seguiu em frente. Anos depois, a decisão original foi esquecida, mas o código permaneceu.

Esse é um dos aspectos mais interessantes dos sistemas legados: eles conseguem preservar conhecimento mesmo quando a organização que produziu esse conhecimento já o perdeu. O sistema continua aplicando uma regra cujo motivo ninguém sabe explicar, processando uma exceção que ninguém lembra de ter criado e mantendo um comportamento que pode não aparecer em nenhuma documentação. O código deixou de ser apenas uma implementação do negócio e passou a ser uma das poucas evidências de como aquele negócio realmente funciona.

É por isso que existe uma diferença enorme entre entender o código e entender o negócio. Um desenvolvedor pode conseguir explicar perfeitamente o que uma determinada rotina faz, quais condições ela verifica e quais dados ela modifica. Isso não significa que ele saiba por que aquela rotina existe, se aquele comportamento ainda é necessário ou quais outros processos dependem dele. É possível compreender completamente a implementação e, ainda assim, não compreender a razão de negócio por trás dela.

Essa diferença ajuda a explicar por que sistemas em COBOL e mainframes continuam existindo, mas também por que o mesmo fenômeno aparece em tecnologias muito mais recentes. O custo e o risco de uma migração são importantes, mas existe uma terceira variável que costuma ser ignorada: conhecimento. Um sistema antigo pode carregar décadas de conhecimento operacional, tratar exceções que ninguém mais lembra, possuir regras que nunca foram documentadas e estar conectado a outros sistemas de maneiras que talvez nem estejam completamente mapeadas. Substituí-lo significa assumir que todo esse conhecimento foi recuperado e que a nova implementação preservará aquilo que realmente importa. E talvez não tenha sido.

É por isso que alguns sistemas continuam vivos muito depois de terem deixado de ser uma escolha tecnológica razoável. O problema não é necessariamente escrever um sistema novo. É descobrir, com confiança suficiente, o que o sistema antigo realmente sabe.

## E se a IA também não entender o legado?

É justamente diante desse problema que a inteligência artificial parece oferecer uma saída. Modelos de linguagem conseguem analisar grandes volumes de código, explicar rotinas, identificar dependências, relacionar estruturas de dados e produzir documentação a partir de sistemas que, até pouco tempo atrás, exigiriam meses de trabalho manual para serem compreendidos. Para uma equipe tentando entender milhões de linhas de código legado, ter uma ferramenta capaz de percorrer esse material, encontrar relações e transformar trechos incompreensíveis em explicações legíveis parece quase óbvio.

E talvez seja mesmo uma das aplicações mais interessantes de IA para engenharia de software. Uma equipe pode utilizá-la para construir uma primeira representação do sistema, identificar módulos críticos, mapear dependências, encontrar padrões, comparar comportamentos e levantar possíveis regras de negócio. Em vez de colocar um desenvolvedor diante de milhares ou milhões de linhas de código e esperar que ele descubra sozinho como aquilo funciona, a IA pode funcionar como uma espécie de guia para a investigação.

O problema é que existe uma diferença entre encontrar aquilo que está no código e descobrir aquilo que o código significa.

Uma IA pode analisar uma rotina e explicar com bastante precisão o que ela faz. Pode identificar que determinado campo é preenchido sob determinadas condições, que uma função é chamada depois de outra ou que uma determinada combinação de valores produz um resultado específico. Pode inclusive encontrar relações que nenhum desenvolvedor perceberia olhando manualmente para uma base de código gigantesca. Mas existe uma pergunta que o código nem sempre consegue responder: por que isso precisa acontecer?

Esse talvez seja o ponto mais perigoso de utilizar IA na modernização de sistemas legados. O modelo pode produzir uma explicação extremamente convincente para um comportamento que ninguém mais entende. E uma explicação convincente não é necessariamente uma explicação correta.

Imagine uma rotina que, em determinadas circunstâncias, aplica uma regra aparentemente estranha a uma operação financeira. A IA consegue encontrar a condição, explicar o cálculo e identificar todas as partes do sistema que dependem daquele resultado. Tecnicamente, sua análise pode estar perfeita. Mas talvez ninguém saiba que aquela regra foi criada há vinte anos para atender a uma condição contratual específica. Ou talvez ela exista porque outro sistema, que também está sendo modernizado, depende daquele comportamento. Ou talvez seja simplesmente uma consequência acidental de uma decisão antiga que nunca deveria ter sobrevivido. O código mostra o que acontece, nem sempre por que acontece.

É aqui que a ideia de utilizar IA para simplesmente reescrever sistemas legados começa a ficar perigosa. É relativamente fácil imaginar um modelo transformando uma aplicação antiga em uma implementação moderna. O problema não está necessariamente na capacidade de gerar o novo código. O problema está em saber se aquilo que foi gerado preserva tudo o que deveria ser preservado e elimina apenas aquilo que realmente pode ser eliminado; equivalência de código não é necessariamente equivalência de negócio.

Uma IA pode concluir que duas partes do sistema são redundantes porque produzem o mesmo resultado nos cenários que conseguiu observar. Pode identificar uma regra que parece obsoleta. Pode sugerir a remoção de uma tabela que não encontra referências explícitas. Pode reconstruir uma funcionalidade com base no comportamento mais frequente observado nos dados. Tudo isso pode parecer razoável e ainda assim estar errado.

O problema fica ainda maior porque sistemas legados frequentemente contêm exatamente aquilo que uma IA tem mais dificuldade para recuperar: contexto ausente. O significado de uma regra pode estar em uma reunião que aconteceu quinze anos atrás, em um contrato que não está disponível, em uma decisão tomada por uma equipe que já não existe ou em uma dependência operacional que não aparece claramente no código. Se essa informação não estiver nas evidências fornecidas ao modelo, não existe garantia de que ele conseguirá recuperá-la por inferência.

E existe uma consequência ainda mais interessante. A IA pode reduzir tanto o custo da engenharia reversa que pode nos convencer de que entendemos um sistema antes de realmente entendê-lo.

Antes da IA, o problema de analisar milhões de linhas de código era tão caro que éramos obrigados a admitir nossa ignorância. Agora podemos gerar documentação, diagramas, explicações e novas implementações rapidamente. Isso é extremamente útil, mas também cria o risco de confundir velocidade de análise com profundidade de compreensão.

Talvez o maior perigo não seja uma IA produzir código errado. É produzir código plausível, bem estruturado e aparentemente equivalente ao sistema antigo, fazendo com que todos acreditem que o problema foi resolvido.

Por isso, a reconstrução de um sistema legado provavelmente precisa continuar sendo uma investigação que combina diferentes fontes de evidência. O código é uma delas, mas os dados históricos podem revelar comportamentos que não são óbvios na implementação. Os logs podem mostrar caminhos efetivamente utilizados. Os testes existentes podem preservar regras que nunca foram documentadas. As integrações podem revelar dependências escondidas. Os processos operacionais podem explicar comportamentos que não fazem sentido olhando apenas para o software. E as poucas pessoas que ainda conhecem o sistema podem fornecer justamente o contexto que desapareceu de todas as outras fontes.

A IA pode atuar como uma camada de interpretação sobre tudo isso. Pode ajudar a organizar evidências, encontrar contradições, levantar hipóteses e apontar partes do sistema que precisam de investigação humana. Nesse cenário, talvez seu maior valor não esteja em dizer qual é a resposta, mas em ajudar a descobrir quais perguntas ainda precisam ser respondidas.

A questão, portanto, não é simplesmente se a inteligência artificial consegue entender um sistema legado. Provavelmente consegue entender uma parte significativa dele, e cada vez mais. A questão realmente difícil é saber se conseguimos distinguir aquilo que a IA efetivamente descobriu daquilo que ela apenas inferiu.

Em um sistema novo, uma inferência errada pode gerar um bug. Em um sistema legado crítico, uma inferência errada pode apagar uma regra de negócio que levou décadas para ser construída e que ninguém sabia mais que existia.

Talvez a IA seja justamente a tecnologia que finalmente permitirá matar alguns dos nossos sistemas legados. Ou talvez ela apenas nos dê uma maneira muito mais eficiente de acreditar que sabemos como eles funcionam.

## E se nós quebrarmos o sistema de propósito?

Existe outra possibilidade interessante quando a documentação não é suficiente e o código já não consegue explicar sozinho todas as regras. Em vez de tentar descobrir tudo apenas lendo o sistema, podemos observar o que acontece quando alteramos deliberadamente seu comportamento. Parece uma ideia estranha quando estamos falando de sistemas críticos, mas existe uma diferença importante entre quebrar um sistema em produção e experimentar com ele em um ambiente controlado.

Imagine colocar uma cópia do sistema em um ambiente de pré produção suficientemente próximo da realidade e começar a fazer perguntas através de experimentos. O que acontece se determinado campo receber um valor diferente? O que muda se uma validação for removida? Quais processos deixam de funcionar quando uma determinada regra é alterada? Quais integrações começam a apresentar comportamentos diferentes? Quais resultados mudam quando modificamos uma condição aparentemente irrelevante? Em vez de apenas perguntar ao código quais são suas regras, podemos observar as consequências de alterar essas regras.

Isso pode revelar dependências que não aparecem de forma evidente na implementação. Uma determinada validação pode parecer desnecessária até ser removida e provocar uma mudança em outro processo. Um campo pode parecer sem importância até receber um valor diferente e alterar o comportamento de uma rotina completamente distante. Uma regra aparentemente isolada pode revelar, através dos efeitos provocados pela sua alteração, que existe algum outro processo dependendo dela.

Essa abordagem é particularmente interessante porque transforma a engenharia reversa em um processo experimental. Em vez de tentar construir uma representação completa do sistema antes de começar a fazer mudanças, podemos formular hipóteses, alterar uma variável por vez, observar os resultados e atualizar nossa compreensão a partir das evidências. O sistema deixa de ser apenas algo que precisamos ler e passa a ser algo que podemos interrogar.

A inteligência artificial poderia tornar esse processo ainda mais interessante. Em vez de simplesmente pedir que uma IA explique milhões de linhas de código, poderíamos utilizá-la para formular hipóteses sobre o comportamento do sistema, sugerir experimentos, identificar quais componentes precisam ser observados e comparar os resultados obtidos com o comportamento esperado. O modelo poderia ajudar a construir uma espécie de mapa causal do sistema a partir das evidências coletadas durante os experimentos.

Isso não elimina o problema de conhecimento, mas muda a natureza da investigação. Se não sabemos por que uma determinada regra existe, talvez possamos descobrir o que depende dela. Se não sabemos se uma determinada condição ainda é necessária, talvez possamos removê-la em um ambiente controlado e observar o que acontece. Se não sabemos o significado de determinado comportamento, talvez seja possível encontrar uma hipótese testável.

Existe, porém, uma condição importante: experimentar não significa simplesmente sair alterando o sistema. Em sistemas complexos, os efeitos podem ser indiretos e aparecer muito depois da alteração original. Um ambiente de pré produção também pode não reproduzir todas as condições existentes em produção, especialmente quando existem integrações externas, grandes volumes de dados ou comportamentos que só aparecem em determinadas situações. Por isso, o valor desses experimentos depende da qualidade do ambiente, dos dados e da capacidade de observar os efeitos produzidos.

Ainda assim, existe uma ideia poderosa por trás disso. Talvez compreender um sistema legado não seja apenas uma questão de ler seu código ou pedir para uma IA explicá-lo. Talvez seja também uma questão de fazer perguntas ao próprio sistema e observar suas respostas.

Depois de décadas funcionando sem que ninguém saiba completamente como, talvez a melhor maneira de descobrir o que um sistema realmente sabe seja, em um ambiente seguro e controlado, começar a fazer aquilo que todo desenvolvedor sênior normalmente evita fazer em produção: quebrá-lo de propósito.

## Antes de substituir, precisamos entender

Existe uma certa ironia na história dos sistemas legados. Durante décadas, tentamos substituí-los porque eram antigos, caros de manter e construídos sobre tecnologias que já não fazem parte do presente. Agora temos ferramentas capazes de analisar grandes volumes de código, reconstruir dependências, produzir documentação e acelerar a engenharia reversa em uma escala que antes seria economicamente inviável. A inteligência artificial pode mudar completamente a economia das migrações, mas talvez ela seja apenas uma parte de uma mudança maior na forma como entendemos esses sistemas.

O código pode ser analisado. Os dados podem ser investigados. Os comportamentos podem ser observados. Hipóteses podem ser formuladas e testadas. Sistemas podem ser colocados em ambientes controlados e deliberadamente modificados para revelar dependências que permaneceram escondidas durante décadas. A inteligência artificial pode ajudar a organizar tudo isso, encontrar padrões, sugerir hipóteses e conectar evidências que seriam difíceis de relacionar manualmente. Pela primeira vez, talvez tenhamos ferramentas suficientes para transformar a modernização de um legado em um processo sistemático de descoberta.

Mas existe uma diferença importante entre descobrir como um sistema funciona e ter certeza de que entendemos tudo aquilo que importa.

Uma regra de negócio pode estar explícita no código, escondida nos dados, preservada em um comportamento aparentemente estranho ou simplesmente existir na memória de alguém que trabalha na empresa há décadas. Podemos encontrar dezenas de evidências sobre o funcionamento de um sistema e ainda assim não saber se encontramos todas as regras que precisam ser preservadas. Esse talvez seja o limite mais difícil de superar, porque não existe uma ferramenta capaz de provar a existência daquilo que não conseguimos mais observar.

Por isso, talvez a pergunta mais importante antes de substituir um sistema legado não seja quanto custa a migração, qual tecnologia será utilizada ou quanto tempo levará para reescrever o código. A primeira pergunta deveria ser muito mais simples: o que exatamente esse sistema sabe que nós precisamos continuar sabendo?

Se conseguirmos responder essa pergunta com confiança, a tecnologia para substituí-lo provavelmente será o menor dos nossos problemas. Se não conseguirmos, talvez ainda não estejamos diante de um sistema pronto para ser desligado, mas diante de um pedaço do conhecimento da empresa que ainda está preso dentro dele.

E talvez seja essa a verdadeira razão pela qual aquele sistema que parece ter saído de um museu continua em produção. Não porque ninguém tenha coragem de substituí-lo, mas porque, depois de décadas, ninguém conseguiu provar que sabe tudo aquilo que ele sabe.
