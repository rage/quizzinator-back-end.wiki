# Taulut

![](http://yuml.me/f43f65c9)

[Muokkaa](http://yuml.me/edit/f43f65c9)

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

# Kontrollerit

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