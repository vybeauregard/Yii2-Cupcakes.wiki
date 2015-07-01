* [Wiki home](../wiki)
* [Tutorial](http://vybeauregard.github.io/Yii2-Cupcakes#models)

We're going to quickly create a Cupcakes class in Gii.

Direct your browser to http://localhost:8000/gii (replacing your host and port names with those configured in your dev environment) and under `Model Generator` click `Start`.
> If you are not running Yii on localhost, you will need to adjust settings in [`config/web.php`](http://www.yiiframework.com/doc-2.0/guide-start-gii.html)

As you begin to type the name of your table (`cupcakes`), Gii will autocomplete based off of what it sees in your database structure. 
![Creating the cupcakes model](https://cloud.githubusercontent.com/assets/9206386/8110145/bd1cc744-1028-11e5-8ae3-94d0ff4ae098.png)
Select cupcakes and Gii will also name your class `Cupcakes` automatically.

If you want to change any of the other fields, you may. There are helpful info tooltips for each form. For our cupcake project, just accept the remaining defaults and click `Preview`.

![Preview the model](https://cloud.githubusercontent.com/assets/9206386/8110438/48c7a04c-102a-11e5-9447-bb2462b02561.png)
No model has been created yet, but you can click on the proposed file name to view what Gii has generated.  This is particularly handy if you are regenerating the model and have customized a previous version of the model. In that case, you will be able to view the file diffs before confirming and overwriting the model.

Because we are creating a new file, just click `Generate` and it will be placed in your `models` folder.

Gii will generate many other helpful classes as well, but for now all we need is a model.

* [Return to Wiki](../wiki)
* [Return to tutorial](http://vybeauregard.github.io/Yii2-Cupcakes#models)