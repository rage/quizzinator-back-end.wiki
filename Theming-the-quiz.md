# Less-variables

The easiest way to them your quiz is by changing the values of the less-variables defined in the <code>css/quiz.less</code> file in the quiz-lib sources (https://github.com/kaint-ohtu/quiz-lib/blob/master/css/quiz.less).

<strong>Heads up! You need to compile the <code>quiz.less</code> file into the <code>build/quiz.min.css</code> file to see the changes you've made. The easiest way to do it is to run <code>grunt</code> in the root of the <code>quiz-lib</code> folder.</strong>

## Variables

<table>
<tr>
<th>Variable name</th>
<th>Description</th>
</tr>

<tr>
<td>
@font_family
</td>
<td>
Font family inside the quiz
</td>
</tr>

<tr>
<td>
@font_size
</td>
<td>
Font size inside the quiz
</td>
</tr>

<tr>
<td>
@font_color
</td>
<td>
Font color inside the quiz
</td>
</tr>

<tr>
<td>
@link_color
</td>
<td>
Link color inside the quiz
</td>
</tr>

<tr>
<td>
@link_color_hover
</td>
<td>
Link color when hovering inside the quiz
</td>
</tr>

<tr>
<td>
@quiz_max_width
</td>
<td>
Maximum width of the quiz
</td>
</tr>

<tr>
<td>
@quiz_border_color
</td>
<td>
Border color of the quiz
</td>
</tr>

<tr>
<td>
@quiz_background_color
</td>
<td>
Background color of the quiz
</td>
</tr>

<tr>
<td>
@quiz_title_background_color
</td>
<td>
Background color of the quiz title
</td>
</tr>

<tr>
<td>
@quiz_title_font_color
</td>
<td>
Font color of the quiz title
</td>
</tr>

<tr>
<td>
@default_button_background_color
</td>
<td>
Background color of all the default buttons inside the quiz
</td>
</tr>

<tr>
<td>
@default_button_font_color
</td>
<td>
Font color of all the default buttons inside the quiz
</td>
</tr>

<tr>
<td>
@primary_button_background_color
</td>
<td>
Background color of all the primary buttons inside the quiz
</td>
</tr>

<tr>
<td>
@primary_button_font_color
</td>
<td>
Font color of all the default buttons inside the quiz
</td>
</tr>
</table>

## Not enough?

Feel free to make any other changes in the <code>quiz.less</code> file. 

**Remember to compile the less-file by running <code>grunt</code>.**

# Template files

Template files are located in the <code>views</code> folder in the quiz-lib sources (https://github.com/kaint-ohtu/quiz-lib/tree/master/js/views). In the the root of the folder are the most common template files, in the <code>widgets</code> folder are templates for the widgets and <code>answers</code> folder templates for the answers.

**Remember to run <code>grunt template-cache</code> after changing the files to write the templates to the template cache.**