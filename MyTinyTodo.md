This is a clone of the original [MyTinyTodo](http://www.mytinytodo.net/) by Max Pozdeev.

MyTinyTodo is a self-hosted Todo-List which convinces by its simplicity. It allows to maintain several different lists, you can assign tags, priorities and due dates to certain tasks.

I used it myself for a long time and decided to fork the project in order to implement some stuff I missed in the original version.


Novelties
------

* **Username/Password**
    Instead of just using a password I introduced a user name. I also implemented a login-interface, so you're free to store your credentials in your browser.
* **Signatures**
    The user gets a signature to be used in external programs. Thus, he doesn't have to publish his credentials.
* **API**
    I introduced an API. Currently, this API just allows the import of items via mail.


State
------
This version is still under development. Feel free to try it, it should be somewhat stable, but don't be surprised if certain features look ugly ;-)
Moreover, if you want to help me or have further feature requests don't hesitate to contact me!


Usage
------

* [Installation](Installation)
   * [Update from MyTinyTodo](Update from MyTinyTodo)
* [API](API)
   * [Local API](Local API)
      * [Mail Setup](Mail Setup)
   * [Ajax API](Ajax API)
* [Dev](Dev)
   * [Build Release](Build Release)
