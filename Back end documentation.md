# Tables

![](https://github.com/kaint-ohtu/ohtu/blob/master/doc/tables.jpg)

## Quiz

<pre>
title:text
id:integer
</pre>

## OpenQuestion

<pre>
question:text
order:integer
id:integer
quiz_id:integer
</pre>

# Controllers

## POST /quiz
<pre>
{
   title: 'My quiz',
   items: [
      {
         type: 'open_question',
         order: 0,
         question: 'My question'
      },
      ...
   ]
}
</pre>

## GET /quiz/{id}
<pre>
{
   title: 'My quiz',
   items: [
      {
         type: 'open_question',
         order: 0,
         question: 'My question'
      },
      ...
   ]
}
</pre>