# Taulut

![](http://yuml.me/f43f65c9)

[Muokkaa](http://yuml.me/edit/f43f65c9)

## Quiz

<pre>
title: Text
id: Integer
</pre>

## OpenQuestion

<pre>
question: Text
id: Integer
quiz_id: Integer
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
         title: 'My question'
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
         title: 'My question'
      },
      ...
   ]
}
</pre>