# Présentation du la classe fraction du tp7
Voice le code de ma classe [Fraction](https://github.com/He202120/Dev-II/blob/main/TP-07-Classe-Fraction) et de ses [testes](https://github.com/He202120/Dev-II/blob/main/TP-07-TEST.py)  

## Programmation Orienté Objet
Cette classe permet de créer un objet fraction sur lequel différentes méthodes orienté objet tels que les accesseur qui servent à nous renvoyer des informations sur les attributs de la classe, Nous avon aussi la surchage des opérateurs qui nous perment de redéfinir la signification des opérateur en fonction de la classe avec comme exemple la fonction "__add__" ou "__sub__. Une autre utilisation de programmation orienté objet est l'encapsulation qui consiste à empêcher l'accès aux données par un autre moyen que les services proposés (attributs et méthodes).

## La gestion des erreurs 
Etant donnée que la classe Fraction s'occupe de créer une fraction nous devions absolument faire attention à deux choses l'une est lors de la création il fallait absolument empêcher l'initialisation d'une fraction avec un dénominateur à 0 ou autre chose qu'un nombre pour les deux attibuts pour éviter cela j'ai placé une raise ValueError (voir ci-dessous) qui se declenche lorsque l'utilisateur introduit 0 au numéro ou lorsque l'utiliseur rentre une valeur qui ne correspond pas à un chiffre.  
  
`if den == 0 or not isinstance(den,int) or not isinstance(num,int):                                                                                           
     raise ValueError("Les deux composants doivent être des entiers et le dénominateur ne peut pas être 0")`

L'autre cas à prendre en compte est lors de la division de deux fraction étant donné que le numérateur de la fraction du dessous passe au dénominateur pour cela le programme déclenche une ZeroDivisonError (voir ci-dessous) lors que le numérateur de l'autre objet vaut 0.  
  
`raise ZeroDivisionError("division par 0 impossible")`


## Les différents testes effectués sur la classe

![image](https://github.com/He202120/Dev-II/assets/92528729/bc63b2f4-ffd6-4cd1-88ec-f4722191b290)

### Ainsi que les testes avec 0
Lors de la création  
![image](https://github.com/He202120/Dev-II/assets/92528729/0a8fa6ec-54d8-4f77-8c7c-a85b0db7e796)  
Lors de la division   
![image](https://github.com/He202120/Dev-II/assets/92528729/a8f4f6c4-bc81-444a-82e6-cd88f02c0226)  




