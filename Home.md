Welcome to the dsa wiki!

The first file is the basic structure of a linkedlist
It has a few problems and according to pylint, it needs a few improvements.
this is the output and rating once run through pylint.






```No config file found, using default configuration``
``************* Module leo``
``C:  3, 0: Invalid class name "linkedList" (invalid-name)``
``C:  3, 0: Old-style class defined. (old-style-class)``
``C:  5, 4: Invalid class name "element" (invalid-name)``
``C:  5, 4: Old-style class defined. (old-style-class)``
``R:  5, 4: Too few public methods (0/2) (too-few-public-methods)``
``W: 18, 8: Access to a protected member _point of a client class (protected-access)``
``E: 31,21: Access to member '_point' before its definition line 32 (access-member-before-definition)``
``W: 17, 8: Attribute 'elem' defined outside __init__ (attribute-defined-outside-init)``
``W: 32, 8: Attribute '_point' defined outside __init__ (attribute-defined-outside-init)``


``Report``
``======``
``24 statements analysed.``

``Statistics by type``
``------------------``

``+---------+-------+-----------+-----------+------------+---------+``
``|type     |number |old number |difference |%documented |%badname |``
``+=========+=======+===========+===========+============+=========+``
``|module   |1      |1          |=          |100.00      |0.00     |``
``+---------+-------+-----------+-----------+------------+---------+``
``|class    |2      |2          |=          |100.00      |100.00   |``
``+---------+-------+-----------+-----------+------------+---------+``
``|method   |6      |6          |=          |100.00      |0.00     |``
``+---------+-------+-----------+-----------+------------+---------+``
``|function |0      |0          |=          |0           |0        |``
``+---------+-------+-----------+-----------+------------+---------+``



``Raw metrics``
``-----------``

``+----------+-------+------+---------+-----------+``
``|type      |number |%     |previous |difference |``
``+==========+=======+======+=========+===========+``
``|code      |25     |71.43 |25       |=          |``
``+----------+-------+------+---------+-----------+``
``|docstring |8      |22.86 |8        |=          |``
``+----------+-------+------+---------+-----------+``
``|comment   |0      |0.00  |0        |=          |``
``+----------+-------+------+---------+-----------+``
``|empty     |2      |5.71  |2        |=          |``
``+----------+-------+------+---------+-----------+``



``Duplication``
``-----------``

``+-------------------------+------+---------+-----------+``
``|                         |now   |previous |difference |``
``+=========================+======+=========+===========+``
``|nb duplicated lines      |0     |0        |=          |``
``+-------------------------+------+---------+-----------+``
``|percent duplicated lines |0.000 |0.000    |=          |``
``+-------------------------+------+---------+-----------+``



``Messages by category``
``--------------------``

``+-----------+-------+---------+-----------+``
``|type       |number |previous |difference |``
``+===========+=======+=========+===========+``
``|convention |4      |4        |=          |``
``+-----------+-------+---------+-----------+``
``|refactor   |1      |1        |=          |``
``+-----------+-------+---------+-----------+``
``|warning    |3      |3        |=          |``
``+-----------+-------+---------+-----------+``
``|error      |1      |1        |=          |``
``+-----------+-------+---------+-----------+``



``Messages``
``--------``

``+--------------------------------+------------+``
``|message id                      |occurrences |``
``+================================+============+``
``|old-style-class                 |2           |``
``+--------------------------------+------------+``
``|invalid-name                    |2           |``
``+--------------------------------+------------+``
``|attribute-defined-outside-init  |2           |``
``+--------------------------------+------------+``
``|too-few-public-methods          |1           |``
``+--------------------------------+------------+``
``|protected-access                |1           |``
``+--------------------------------+------------+``
``|access-member-before-definition |1           |``
``+--------------------------------+------------+``



``Global evaluation``
``-----------------``
``Your code has been rated at 4.58/10 (previous run: 4.58/10, +0.00)```

This is not optimal as you may imagine but i think it's a good thing because I get to learn what's wrong with it. Any help would be appreciated.
