include ../../options.mk




EXE = $(HDBASE)\GAMES\S\Shuttle\data\Shuttle
#EXE = new_object

all :  $(EXE)
ASMEXE = vasmm68k_mot -no-opt -nosym -kick1hunks -maxerrors=0 -I$(HDBASE)/amiga39_JFF_OS/include -I$(WHDBASE)\WHDLoad\Include -I$(WHDBASE)  -nosym -Fhunkexe

$(EXE) : shuttle.asm
	$(ASMEXE) -o $(EXE) shuttle.asm
