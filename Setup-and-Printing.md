### Setup:
Setting up your IDE (integrated development environment) starts by downloading a glorified text editor. There's a bunch to choose from, but my choice is always going to be VS Code (https://code.visualstudio.com/). An IDE, in this case, is going to be used to write and compile (run) code, though you could opt to code everything in Notepad. However, as with spellcheck, if you don't have it, you'll realize that you're likely mispelling words and in code, mispelled words means **death** (it'll stop working). Therefore, a good IDE should have the ability to read your code as you work and show errors/warnings.
### Why VSCode?: 
It's got plugins - a LOT of plugins which allows for aesthetic customizaiton and tons of plugins that can help with the developemnt workflow. We'll talk more about which plugins I use and from there, you can always add more if you find them. 

**TLDR**: It looks good, it works well, has good customization (and its an allowed install on work computers)

### Installation and Setup:
Installation is quite straightforward
1. Start by downloading VSCode through the link above.
2. That's it for installation
Setup
3. Go to extensions (on the lefthand side), and look up "Python". Installing thi should download Python as well as all dependencies needed for programming in Python. 
4. I'd also recommend downloading the Jupyter notebook plugin for easier compiling and debugging of code. 
5. I'd highly recommend downloading Prettier as well for linting (makes things look better)
Now you're ready! Hit new file and select Jupyter notebook (.ipynb) and let's move onto some coding.
### Printing 
Printing does exactly what it seems. It takes whaever you want and puts it onto your screen (terminal). The syntax (the grammar of our langauge) is:
>     print("Hello World!")

with everything between the quotation marks being printed to the screen. 
As a result, our output from the above code would be
>     Hello World

This (in Python) also adds a new line, which means that for every print, it'll move to a new line. Let's take the code
>     print("Hello")
>     print("World!)

would print
>     Hello
>     World!

Now you try to have your code print out the following 
>     <(o_o)>

and (keep reading after trying this one)
>     \o/
>      |
>     /  \

You'll notice that your code "throws an error". Your compiler (the thing running the code) is telling you that your grammar is wrong and it doesn't understand. This is due to something called escape sequences.

**Escape Sequences**: Special character combinations that tell your code you want it to do something *special*. Let's go way back to the second thing we printed
>     Hello
>     World!

How might we be able to accomplish this using a single print statement? This is where escape sequences come in! We can tell the computer that after Hello, we want a new line before printing World! We do this through the following:
>print("Hello\nWorld!")

There are a multitude of them, though I'll list the most common ones below. These will ALL start with a backslash (above your enter key) and a letter/symbol, instructing your computer what you want to do.
- \n creates a new line (or a line break)
- \t creates a tab 
- \\\ allows you to print a backslash
- \\" allows you to print a " (double quote)
- \\' allows you to print a ' (single quote)

Now for some more complex projects to start fiddling with, try to only use letters/numbers/symbols to draw out a house in your terminal! Do it again, but for an animal of your choice. 

**Errors:**
Errors are normal to get, though it's important that we learn to interpret them for the future. This won't be something accomplished at once, but instead over your entire experience while coding. VScode is prett alright at pointing you into the right direction of the problem as shown below when I tell the computer to run the following:
>     print("\\")

Can you spot the error in the code? Take a moment to look and really try to see what is incorrect and we'll see what the compiler tells us.

If you've found it (or given up), the compiler tells us the following immediately:
>     Cell In1, line 1 
>     print("\\") 
>             ^ 

>SyntaxError: unterminated string literal (detected at line 1)

It tells you plainly that the error lies in your print statement and the character likely causing the problem too! Correct this issue and we'll continue onto the next unit.