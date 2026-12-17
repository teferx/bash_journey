# bash_journey (raw workbook)
Something I consider usefull

### shortcuts 

from bash.cyrciti.biz

```
CTRL + L : Clear the screen.
CTRL + W : Delete the word starting at cursor.
CTRL + U : Clear the line i.e. Delete all words from command line.
Up and Down arrow keys : Recall commands (see command history).
Tab : Auto-complete files, directory, command names and much more.
CTRL + R : Search through previously used commands (see command history)
CTRL + C : Cancel currently running commands.
CTRL + T : Swap the last two characters before the cursor.
ESC + T : Swap the last two words before the cursor.
CTRL + H : Delete the letter starting at cursor.
```

from bash-oneliner

```
Ctrl + a : move to the beginning of line.
Ctrl + d : if you've type something, Ctrl + d deletes the character under the cursor, else, it escapes the current shell.
Ctrl + e : move to the end of line.
Ctrl + k : delete all text from the cursor to the end of line.
Ctrl + l : equivalent to clear.
Ctrl + n : same as Down arrow.
Ctrl + p : same as Up arrow.
Ctrl + q : to resume output to terminal after Ctrl + s.
Ctrl + r : begins a backward search through command history.(keep pressing Ctrl + r to move backward)
Ctrl + s : to stop output to terminal.
Ctrl + t : transpose the character before the cursor with the one under the cursor, press Esc + t to transposes the two words before the cursor.
Ctrl + u : cut the line before the cursor; then Ctrl + y paste it
Ctrl + w : cut the word before the cursor; then Ctrl + y paste it
Ctrl + x + backspace : delete all text from the beginning of line to the cursor.
Ctrl + x + Ctrl + e : launch editor defined by $EDITOR to input your command. Useful for multi-line commands.
Ctrl + z : stop current running process and keep it in background. You can use `fg` to continue the process in the foreground, or `bg` to continue the process in the background.
Ctrl + _ : undo typing.
```



## some raw notes

what actions bush performs in which order

1. concept as *redirections*.....
2 c*command substitution*



#### Command Substitution

I liked this two references:
- brief introduction: [https://bash.cyberciti.biz/guide/Command_substitution](https://bash.cyberciti.biz/guide/Command_substitution)
- some deep features:  [gnu.org../manual/....Command-Subtitution](https://www.gnu.org/software/bash/manual/bash.html?utm_source=chatgpt.com#Command-Substitution)
			[some_training_challenges](https://bash.cyberciti.biz/guide/Chapter_5_Challenges)


## Newplan

Here is my enhanced plan how to learn bash as quickly as possible. 

1) Where I will ask smth:
Notebool LM -- add there 
https://bash.cyberciti.biz/ and  https://www.gnu.org/software/bash/manual/bash.html

2) some  random sophisticated script: (from  https://bash.cyberciti.biz/guide/Shell_Comments)
ask claude to create simillar task that will require to use all the shell features as is in this script

ask chatgpt to explain the script step by step.
ask NotebookLM to show you a clear and  reachfull explanation of each concept. 



### Example Reference Script(TASK):
посмотри вот этот скрипт пожалуйста , придумай задачу, похожую на ту что решает этот скрипт, но чтобы все же мне пришлось придумывать решение этой задачи своим  скриптом с нуля, и чтобы мне потребовалось утилизировать все feature возможности bash задействованные в этом скрипте: 


```bash
#!/bin/bash
# Purpose: A simple shell script to convert text file links into HTML newsletter
# Usage: ./script-name text-file.txt
# --
# Input file format:
# Page title|Short description|URL
# --
# Author: Vivek Gite under GPL v2.x+
# Last updated: 13/Dec/2011
# --------------------------------------------------------------------------------
set -e

input="mk.newsletter.txt.d/${1##mk.newsletter.txt.d/}" # get input
output="/tmp/html-newsletter.txt.html"  # write HTML newsletter (output)  
_line=1
_maybe="$(ls -1t $input | head -1)"

# Failsafe
[ ! -f "$input" ] && { echo "$0: Error $input file not found. Maybe try:"; echo "$0 $_maybe"  ; exit 1; }

# main logic 
echo '<ul>' >$output
while IFS='|' read -r t d u
do
	[[ $t =~ "#" ]] && continue
	[[ $t == "" ]] && { echo "Title \$t missing at $_line in $input"; exit 1; }
	[[ $d == "" ]] && { echo "Description \$d missing at $_line in $input"; exit 2; }
	[[ $u == "" ]] && { echo "URL \$u missing at $_line in $input"; exit 3; }
	[[ $u =~ .*https://* ]] || { echo "$u error "; exit 4; }
	echo '<li>' >>"$output"
	echo "<strong><a href='$u'>$t</a></strong><br/>" >>"$output"
	echo "$d" >>"$output"
	echo '<br/></li>' >>"$output"
	_line=$(( $_line + 1 ))
done <"$input"
echo '</ul>' >>$output

# Make sure all urls exists 
echo "Validating urls .... "
urls="$( lynx -dump -listonly $output | sed -e '/^[[:space:]]*$/d' -e 's/^.*[[:digit:]]\. //g' -e '/^References/d' )"
for u in $urls
do
	out=$(curl -k -I -L -s  "$u" | grep -E -i 'http/[[:digit:]]*')
	if [ "$out" != "" ]
		then
			if [[ $out =~ .*200.* ]]
				then
					#echo "✅ Site is up with HTTP code 200"
					continue 
				else
						echo "❌ Site did not return HTTP code 200"
						echo "Headers info for $r:"
						echo "$out"
						exit 5
			fi
	fi
done
echo "Wrote $output and now opening file in the default browser ..."
echo 
xdg-open "$output"
```


## MY TASK 

Напиши скрипт `afisha.sh`, который превращает текстовый список мероприятий в HTML-страницу, проверяет все ссылки на ней и открывает результат в браузере.

```bash
./afisha.sh december.events
```

**Формат входного файла** (лежит в каталоге `events.d/`):

```
# дата;название;место;ссылка
2026-12-19;Зимний маркет;Центральная площадь;https://example.com
2026-12-21;Лекция о Linux;Библиотека;https://www.gnu.org
```

**Требования**

1. Аргумент можно передать как `december.events` или как `events.d/december.events`, оба варианта должны работать.
2. Если файла нет, скрипт сообщает об этом и подсказывает команду запуска с самым свежим файлом из `events.d/`.
3. Строки, начинающиеся с `#`, пропускаются.
4. Если какое-то поле пустое, скрипт называет поле и номер строки в файле. У каждого поля свой код выхода.
5. Дата должна иметь вид `ГГГГ-ММ-ДД`, а ссылка начинаться с `http://` или `https://`. Иначе это ошибка со своим кодом.
6. Результат пишется в `/tmp/afisha.html` в виде таблицы: дата, название в виде ссылки, место.
7. После генерации скрипт извлекает ссылки **из готового HTML** (а не из входного файла) и проверяет каждую с учётом редиректов, не скачивая страницу целиком.
8. Если ссылка отвечает не 200, скрипт печатает ❌, саму ссылку и полученные заголовки, затем завершается с ошибкой.
9. Если всё хорошо, он сообщает путь к файлу и открывает его.
10. Любая неожиданная ошибка команды должна останавливать скрипт.

**Чек-лист возможностей** (загляни после того, как продумаешь решение)

- `set -e`, `$0`, `$1`, `${var##шаблон}`
- `$( )` с конвейером, `$(( ))`
- `[ ! -f ]`, `[[ == ]]`, `[[ =~ ]]`, `&&`, `||`, группировка `{ …; }`
- `while IFS=… read -r … done < файл`, `for`, `continue`, `if/else`
- `>`, `>>`, `exit N`, экранирование `\$`
- `ls -1t`, `head`, `grep -E -i`, `sed -e` с классами `[[:space:]]` и `[[:digit:]]`
- `lynx -dump -listonly`, `curl -I -L -s -k`, `xdg-open`

**Проверь себя**

- Добавь ссылку `https://httpbin.org/status/404`: скрипт должен упасть на проверке.
- Используй ссылку с якорем (`https://example.com/#top`): строка не должна пропасть.
- Укажи несуществующий домен: должно появиться понятное сообщение, а не молчаливый выход.
- Поставь комментарий перед строкой с ошибкой: номер строки должен остаться верным.

Последние три проверки не случайны: в исходном скрипте в этих местах есть слабости. Ещё там используется неопределённая переменная `$r`, а подсказка про свежий файл не срабатывает именно тогда, когда нужна. Попробуй разобраться почему, это хорошая разминка.

Когда напишешь своё решение, присылай, разберём.




####



