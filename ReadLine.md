readline()  
rl_clear_history()  
rl_on_new_line()  
Tell the update routines that we have moved onto a new (empty) line, usually after ouputting a newline.   
rl_replace_line()  
rl_redisplay()  
Change what's displayed on the screen to reflect the current contents of rl_line_buffer.   
add_history()  

 So, one might say

char *line = readline ("Enter a line: ");

in order to read a line of text from the user. The line returned has the final newline removed, so only the text remains.

If readline encounters an EOF while reading the line, and the line is empty at that point, then (char *)NULL is returned. Otherwise, the line is ended just as if a newline had been typed.

If you want the user to be able to get at the line later, (with C-p for example), you must call add_history () to save the line away in a history list of such lines.

add_history (line);

For full details on the GNU History Library, see the associated manual. 