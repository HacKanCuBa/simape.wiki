# Codeando 

Es menester seguir la [guía de Zend](http://framework.zend.com/manual/1.12/en/coding-standard.coding-style.html) a la hora de escribir código.  
Cualquier otra guía de buenas prácticas para escribir código, mientras se mantenga de manera uniforme, será aceptada.  

Tener en cuenta los [PHPDocumentor Tags](http://manual.phpdoc.org/HTMLSmartyConverter/HandS/phpDocumentor/tutorial_tags.pkg.html) **siempre**.  

## Trabajando colaborativamente

Es importante llevar un registro del código que cada desarrollador escribe.  Implementar GIT resuelve la mayoría de las cuestiones, pero ¿cómo asegurar quién ha escrito qué?  GPG al rescate: GIT permite emplear una llave GPG para firmar cada *commit* y cada *tag*:  
 * Para *commit*  
   * `git commit --gpg-sign ...`  
   * `git commit -S ...`  
 * Para *tag*  
   * `git tag -s ...`  

Las llaves deben estar previamente firmadas por al menos el lider del proyecto, y se encuentran listadas en la sección de [contribuidores](https://github.com/HacKanCuBa/simape/wiki/Contribuidores).  

***¡¡Es obligatorio firmar cada commit y tag!!***

 * [¿Cómo hago para ver las firmas?](http://mikegerwitz.com/papers/git-horror-story)
 * [¿Por qué tanta paranoia?](http://mikegerwitz.com/papers/git-horror-story)

---

## Es importante seguir el Principio de Kerchoof
A la hora de escribir código que impacte en la seguridad del sistema
> A cryptosystem should be secure even if everything about the system, except the key, is public knowledge.

---

### Constantes 

  * Las constantes se escriben íntegramente en mayúscula.
  * Si son globales: comienzan con `SMP_`.
  * Si no son globales:
    * Si pertenecen a una clase: no comienzan por ningun texto en particular.
    * Si pertenecen a un trait o interface: comienzan por el nombre del mismo.
    * Para todo otro caso: comienzan con el nombre del archivo.

### Funciones / Métodos 

  * En lugar de escribir funciones, puede que sea conveniente usar una clase de métodos estáticos.  Salvo que se justifique lo contrario, éste debería ser el procedimiento.

### Convenciones codeando 

Para las clases (y traits) los seters y geters no deben hacer otra cosa que afectar a propiedades de dicha clase (o trait).  Para indicar que se almacena un valor en otro lugar, nombrar al método como _store\_inX_.  Asimismo, para indicar que se recupera un valor, _retrieve\_fromX_.  Donde X podría ser la DB o $_SESSION..._

### Otras 

  * Leer esto respecto de pass-by-reference y el operador &: http://schlueters.de/blog/archives/125-Do-not-use-PHP-references.html  