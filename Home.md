## Useful links to documentation

- [Read the docs tutorial](https://docs.readthedocs.io/en/stable/tutorial/index.html)
- [RST format presentation](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html)


## How to

### Insert an image

``` txt
.. figure:: url/rel_path
    :align: right
    :figwidth: 300px

    Write a legend
```

### Create a link

```txt

This is an `inline link <https://some.adresse.somewhere>`_.

This is a `ref link`_.

.. :_a ref link: https://some.adresse.somewhere
``` 

### Create links to other part of the doc

```txt
Check out the :doc:`usage` section for further information, including
how to :ref:`installation` the project.
``` 

```txt
:doc:`usage`
``` 

will refer to the file name.


```txt
:ref:`installation`
``` 

will refer to subsection marked with `.. _installation:`   

### Create a note

```txt
.. note::

   Blablabla


``` 

