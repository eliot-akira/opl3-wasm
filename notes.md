




AdLib soundcard's OPL3 chip (YMF262) 



Many filetypes are accepted, including .a2m, .amd, .rad, .fmc, .s3m, .mptm, and .fur. These modules are either playable on hardware or have a path to hardware playability via .vgm export. The modules are still preferred to match the rest of the file formats.


https://moddingwiki.shikadi.net/wiki/IMF_Format

Source: https://web.archive.org/web/20141013120106/https://ugcs.caltech.edu/~john/computer/opledit/tech/opl3.txt

https://web.archive.org/web/20081228102254/http://www.ugcs.caltech.edu/~john/computer/opledit/tech/sbprog.txt


https://pckf.com/viewtopic.php?t=988

Note by Mavineous - who creates opljs

http://www.ugcs.caltech.edu/~john/computer/opledit/tech/opl3.txt

IMF files work like this:

<register> <value> <delay> <delay>

Each one of <these> is a byte, and it repeats until the end of the file. The delays are usually zero, which gives IMF files their characteristic look in a hex editor.

If you jump to the "Register Map" section in that document it will list all the values for the <register> byte. For example if <register> is 0xA0 then you will be setting the frequency of the note on channel zero. If you write 0x20 into register 0xB0 you will enable the 'keyon' bit (D5 in the diagram) and start playing a note on channel zero. Of course if you *do* write 0x20 here you will also set the block number (read: octave) and the upper two bits of the note frequency all to zero, which is probably not what you want. So you need to remember what was at register 0xB0 before and just add or subtract 0x20 from it to set or unset the fifth bit.

And that's just to turn a note on and off, it's much worse when setting instruments!

You're far better off composing some music in another format and then using a program to generate the IMF. I would recommend composing the music in MID format, converting it to CMF, using SBTimbre's nice DOS-based GUI to create some interesting sounding instruments for the CMF then convert the CMF to IMF.
