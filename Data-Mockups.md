Data we used:

***


User = {

  name,

  email,

  password,

  address: {

    state,

    district,

    city,

    landmark2,

    landmark1,

    pin,

    geoCode: { longitude, latitude },

  },

};

***

Shopkeeper = {

  name,

  email,

  password,

  shop: { name, description },

  address: {

    state,

    district,

    city,

    landmark2,

    landmark1,

    pin,

    geoCode: { longitude, latitude },

  },

  openingTime: [mon, tue],

  closingTime: [mon, tue],

  materials: [{ name, availableNumber, price, extraInformation: {} }],

  slotTiming, //(in Minutes), // max-time: 1hour, min-time: 10min

  bookingOpen, // 5 day

  totalSlots: 5,

  bookings: {

    '2020-06-03': {

      '18:00:00.000Z': [

        { bookedBy, wantThings: { name, qty }, moneyToPay, feedBack },

      ],

    },

  },

};

***

AppOwner = { name, email, password };
