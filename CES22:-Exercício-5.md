# Exercício 5: Proxy

Deve-se implementar uma aplicação proxy que intermedie a comunicação entre um servidor e um cliente.

## Implementação

Foram feitos três diferentes pacotes de código fonte contendo as classes _WebServer, WebRetriever e Proxy_. Os códigos do _WebServer e WebRetriever_ foram baseados em classes vistas em sala de aula, principalmente no que diz respeito a suas principais funções, mas foram feitas algumas alterações.

Cada classe tem sua própria main, portanto, para utilizarmos a aplicação proxy deve-se executar primeiramente o _WebServer_, que cria um servidor e aguarda uma conexão; em seguida executamos o _Proxy_, que na sua construção, cria um cliente para o _WebServer_ e cria um novo servidor em outra porta que aguarda também uma conexão; finalmente, executamos o _WebRetriever_, que encontra o servidor proxy e se conecta.

Feito isso, o cliente (_WebRetriever_) será orientado a digitar o nome do arquivo que deseja abrir, isto é, no diretório do projeto há _três arquivos .txt (hello.txt, uhul.txt e teste1.txt)_ e ao digitar o nome do arquivo que deseja abrir o cliente envia a requisição para o servidor proxy, que reencaminha para o_ WebServer_ que retorna o texto contido no arquivo solicitado. A partir daí, o caminho contrário é feito: o servidor retorna o texto ao proxy e o proxy ao cliente.

Se o input do cliente for `null` (somente o \n), a conexão é encerrada em cada uma das classes.

Além disso, setando as portas corretas, o _WebServer e WebRetriever_ conseguem funcionar também sem o _Proxy_.

## Link para o vídeo

<https://youtu.be/rysX45Ze6Vo>