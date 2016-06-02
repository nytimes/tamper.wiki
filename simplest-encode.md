var createEncode = require('../');

// Setup some fake data for our example
var FOR_EXAMPLE = {
	attrName: 'andySnack',
	possibilities: [
		'cigarette',
		'dietcoke',
		'booger'
	],
	data: [
		{id: 0, andySnack: 'cigarette'},
		{id: 1, andySnack: 'cigarette'},
		{id: 2, andySnack: 'cigarette'},
		{id: 3, andySnack: 'cigarette'},
		{id: 4, andySnack: 'cigarette'},
		{id: 5, andySnack: 'dietcoke'},
		{id: 6, andySnack: 'cigarette'},
		{id: 7, andySnack: 'cigarette'},
		{id: 8, andySnack: 'dietcoke'},
		{id: 9, andySnack: 'dietcoke'},
		{id: 10, andySnack: 'cigarette'},
		{id: 11, andySnack: 'cigarette'},
		{id: 12, andySnack: 'booger'},
		{id: 13, andySnack: 'cigarette'},
		{id: 14, andySnack: 'cigarette'},
	]
};

// Initialize encode
var encode = createEncode();

// Add a packed attribute
encode.addAttribute({
	attrName: FOR_EXAMPLE.attrName,
	possibilities: FOR_EXAMPLE.possibilities,
	maxChoices: 1
});

encode.pack(FOR_EXAMPLE.data);

console.log('Tamper pack:');
console.log(encode.toJSON());

////////////

{
  "version": "2.1",
  "existence": {
    "encoding": "existence",
    "pack": "AAAAAAEH//w="
  },
  "attributes": [
    {
      "encoding": "integer",
      "attr_name": "andySnack",
      "possibilities": [
        "cigarette",
        "dietcoke",
        "booger"
      ],
      "pac\nk": "AAAAAwZVZaXU",
      "item_window_width": 2,
      "bit_window_width": 2,
      "max_choices": 1
    }
  ]
}
