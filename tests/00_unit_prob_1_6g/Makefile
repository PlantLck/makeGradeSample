pass: ../../src/*.py accepts.txt rejects.txt
	python3 unit.py && echo 100 >pass \
	|| ([[ "$$IS_PIPELINE" ]] && exit 1 \
	|| (echo "Test failed. Press enter to debug:" && read && $(MAKE) debug && exit 1))

.PHONY: debug
debug:
	@echo "=== Debugging Test for prob_1_6g ==="
	@echo "This will run the test in the Python debugger (pudb)."
	@echo "You can step through to see which inputs fail."
	@echo "Press 'q' to quit the debugger."
	@echo ""
	pudb unit.py