> This document is a work in progress, but feel free to add resources/tools/tips in the mean time :)

Since Microsoft doesn't publish the recorded game file format anywhere, we have to figure it out ourselves to add new features or support new game versions in RecAnalyst.

## Resources

There've been many people who have worked on reverse-engineering the format throughout the years, and their work can often be referred to when adding new RecAnalyst features. Some resources:

 - bari's MGX format description: https://web.archive.org/web/20160310131209/http://aocai.ninja-web.net/tool/mgx_format.html. This has pretty much been the go-to resource.
 - AoK Trigger studio: https://github.com/mullikine/aokts. It deals with Scenario files, but they share some parts with recorded game files, such as the Trigger Info block. AoKTS supports most versions of Age of Empires, including recent HD Editions.
 - Biegleux's original Pascal RecAnalyst: https://github.com/biegleux/recanalyst. This or older versions of PHP RecAnalyst can be good resources, particularly if a newer version of RecAnalyst fails for a file that did work in an older version.
 - stefan-kolb's AoC MGX format repository: https://github.com/stefan-kolb/aoc-mgx-format. It contains a Ruby parser, and describes many more Body actions (see [High-level format](#high-level-format)) than RecAnalyst currently does.

## High-level format

Recorded games are split up in two parts. First is the Header part, which is compressed using the DEFLATE algorithm and contains a lot of metadata about the game. For example, player information, the map, and starting units are all stored in the compressed header. Second is the Body part, which is not compressed. It consists of a list of actions, chat messages and Sync operations.

## Supporting new versions

Most of the time the changes between versions aren't major. Usually there are only a few offsets that change, because a few fields might be added. Also, if changes happen in the "body" of the file (so, the list of actions that players take), it doesn't tend to break RecAnalyst, because all actions follow a similar data format and can be skipped in a generic way. The length of the action data comes first, the action data second. It's the metadata that's more volatile.

Most of the time RecAnalyst only breaks after a certain point in the file because data fields were added or removed in a new game version. To make RecAnalyst read the new version properly, it's sufficient to make it skip the new fields (if they're interesting, we can add support for reading them later). To skip the new fields, all we need to know is their size. It's not very elegant, but adding `printf`s all over the place with a label and the current position in the file can help:

```php
printf("Breaks at %d\n", $this->position);
```

[WIP, the actually useful bit is coming soon™]

<!-- Actually it's right here as a comment. Please don't hurt me.
This is an excerpt of an email explaining how I went about adding MSX2 support. Thanks to that curious person for asking! :)

I think this works as an introduction for this document, but I'd prefer to rewrite it in a more neutral way than this first-person tale before publishing it proper.

For MSX2 support, I first figured out _where_ things actually went wrong. So I added a `var_dump($analysis)` just before the line that threw an exception, in the middle of an analysis. At that point some data points will already be filled out in the resulting object. I looked for the various data points in that object to check that they were right. In this case, the map ID and map name were correct, but the map size and population limits were not. (They were filled, but they had the wrong values, because they were read from the wrong positions. The map size was somewhere in the millions, whereas it should be 220 for a large map.)

I try it with a file that works (usually a UserPatch recorded game) and find the relevant file offsets by
adding those position `printf`s right before the line that reads the data that I need (eg. map size and pop
limit). Then I try it with the file that doesn't work (eg. an `msx2` recorded game), but where I do know the
stats like population limit, or the civilisations that players used. In that case I add `printf`s right after
the lines that still worked, and before the lines that read the wrong data. Then I dig around in a hex
editor around the _wrong_ file offset position looking for the _correct_ data, and add an `if` to skip the
right amount of bytes. This is a good example:

https://github.com/goto-bus-stop/recanalyst/commit/1beeb11768afe5d550fa077e0c4c5f83b8ae6054#diff-6947968365376620dce71c13fca3b63cR535

Here I knew that the diplomacy lock value and the difficulty level that were read by RecAnalyst were
correct, but the player info was not. so I went to find the difficulty level in the header, and then found
the start of the player info block (which was otherwise still the same as in older files). In this case
there were 16 extra bytes in the new file that were absent in the old, just before the player info block.
-->
## Tools

 - [Ghex](https://wiki.gnome.org/Apps/Ghex) for Linuxers (`apt install ghex`)
 - [Frhed](http://frhed.sourceforge.net/en/) for Windowsers