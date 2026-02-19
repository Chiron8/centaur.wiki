# What are they?

a .centaur file is just a sequence of bash commands to install a package. Inspired by portage's ebuilds, these files turn centaur into a compile-based package manager. I've designed the syntax of these files to be as easy to create and use as possible and what better way of doing this than parsing bash (which so many people know already). 

## Features
- *Mostly* Bash (which means all the CLI commands you normally use will work in .centaur files)
- Comments
- Environment variables
- More stuff coming later because I've just started making this project :P

# Creating .centaur files

## Rules

There are a couple of things that you need to remember when writing .centaur files:

### Each command is separated by a blank line

```bash
# Do this:
mkdir example_dir

cd emable_dir
```

### Two adjacent lines will be concatenated together

```bash
# These two lines:
echo "This is the first line
and this is the second line"

# Will be executed like this:
echo "This is the first line and this is the second line"
```

A space character (" ") will be joined inbetween.
This is mainly used for making long commands easier to read.

### Each line has a character limit a 250 characters

Sorry, my C skills aren't great and I will be eventually implementing a way for any number of characters in one line, but for now this is    good enough. Use the tip above for overcoming this.

### Comments (#)

pretty self-explanatory

```bash
# I am a comment, the rest of this line will be ignored by the parser
```

### Naming

Please follow this standard:
```bash
[Package Name]-[Package Version].centaur

# For example:
writedoc-2.3-p1.centaur
```