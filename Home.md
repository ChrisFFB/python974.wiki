Welcome to the python974 wiki!

  **En cours de construction.**

``
# Flocon de Koch

## Exemple de récursivité

```Python
from turtle import *
def koch(longueur, n):
	if n == 1:
		forward(longueur)
	else:
		koch(longueur/3,n-1)
		left(60)
		koch(longueur/3,n-1)
		right(120)
		koch(longueur/3,n-1)
		left(60)
		koch(longueur/3,n-1)		
def flocon(taille,etape):
	koch(taille, etape)
	right(120)
	koch(taille, etape)
	right(120)
	koch(taille, etape)	
up()
goto(-180,5)
down()
speed(0)
color("blue")
flocon(400,3) # à modifier pour changer le flocon
done()