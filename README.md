# food-ordering-website_dashboard_project
import React from 'react';
function Food() {
  const menuItems = [
    {
      name: 'Burgur',
      category: 'Fast Food',
      price: 150,
image: 'https://content.jdmagicbox.com/comp/kolkata/w7/033pxx33.xx33.200313201742.r2w7/catalogue/biggies-burger-kolkata-fast-food-vvigq8l1jl.jpg;', 
    },
    {
      name: 'Chapati',
      category: 'Dinner', 
      price: 250,
      image: 'https://static01.nyt.com/images/2023/04/14/multimedia/14KOMOLAFE-rex1-chapa-mzjb-copy/14KOMOLAFE-rex1-chapa-mzjb-superJumbo.jpg', 
    },
    {
      name: 'Chicken Chilli',
      category: 'Non Veg',
      price: 200,
      image: 'https://cdn.itvbd.net/contents/cache/images/640x359x1/uploads/media/2025/01/03/cc98c9df2e0b90b4bf60ff825577db99-6777d214dc5b4.jpg?jadewits_media_id=97996', 
    },
    {
      name: 'Chowmin',
      category: 'Fast Food',
      price: 160,
      image: 'https://vegecravings.com/wp-content/uploads/2019/04/Vegetarian-Chowmein-Recipe-Step-By-Step-Instructions.jpg',
    },
    {
      name: 'Capichino',
      category: 'Coffee',
      price: 100,
import React from 'react';
function Food() {
  const menuItems = [
    {
      name: 'Burgur',
      category: 'Fast Food',
      price: 150,
image: 'https://content.jdmagicbox.com/comp/kolkata/w7/033pxx33.xx33.200313201742.r2w7/catalogue/biggies-burger-kolkata-fast-food-vvigq8l1jl.jpg;', 
    },
    {
      name: 'Chapati',
      category: 'Dinner', 
      price: 250,
      image: 'https://static01.nyt.com/images/2023/04/14/multimedia/14KOMOLAFE-rex1-chapa-mzjb-copy/14KOMOLAFE-rex1-chapa-mzjb-superJumbo.jpg', 
    },
    {
      name: 'Chicken Chilli',
      category: 'Non Veg',
      price: 200,
      image: 'https://cdn.itvbd.net/contents/cache/images/640x359x1/uploads/media/2025/01/03/cc98c9df2e0b90b4bf60ff825577db99-6777d214dc5b4.jpg?jadewits_media_id=97996', 
    },
    {
      name: 'Chowmin',
      category: 'Fast Food',
      price: 160,
      image: 'https://vegecravings.com/wp-content/uploads/2019/04/Vegetarian-Chowmein-Recipe-Step-By-Step-Instructions.jpg',
    },
    {
      name: 'Capichino',
      category: 'Coffee',
      price: 100,
      category: 'Coffee',
      price: 100,
      image: 'https://media.istockphoto.com/id/505168330/photo/cup-of-cafe-latte-with-coffee-beans-and-cinnamon-sticks.jpg?s=612x612&w=0&k=20&c=h7v8kAfWOpRapv6hrDwmmB54DqrGQWxlhP_mTeqTQPA=', 
    },
    {
      name: 'Green Tea',
      category: 'Tea',
      price: 160,
      image: 'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/ /D2R4KW/BtB3yc21WWx0WVH4QNvcgOjZFVkFCq/cklckp/eU0pqMymgYmfMrExdQysTsmggGICJpiQgalTvI23fstRB9rTW7miX1GUmica3eQ2Cltgoa3Evs76lTnAAUyYwjszaPFSrXfIdOho/ZA5BPQ2clR2I/RN6kST1JyVIXYRbfYio8fq/Z27uz6LV7ek0tJ3GPRcV6sHwOR5Hl6IWs8FerKygZ7yYB5KSk1clhUtJqwk+ 2PGaTJDKlUmNmMcQf76Jpw/itw5w0UnSCCC/4bTvOW6vDop2+TWEmh9dcR0vLsyAHY3jHIb7/NIHXziJIOl2o9Iztn+9lqrfVi86qMHEy9jZiIxkdNkBSuiQG6HADVOxiDE4MjffxTo03Ce6ySIwCfp/RLqNYseC0kH8E2vKYLnRyMb8wIP0YkB//2Q==', 
    },
    {
      name: 'Idali Dosha',
      category: 'Break Fast',
      price: 160,
      image: 'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/ /FLUYi49Ae0HCx0yyc/ CxiIH1achXVeprkB3mNT9F3QYWOSJ01P/kTACXzlpNRLG2hVx5CN5KkgPBrssiks/RyWAAUhtd+ +keidCNS/RdiWKhKBAoTgDCj7bAmFF0JduoDuQ3V1cVIZsw4g2ReM1CcCVslyWYZkMas+WkTrvy0F/ /ZLHzBHGHi4l/8Axz/6+D7bCGpnqBcKUDWuIvXOvGHqtkw5zFn+tWuesTkfZehHMXd+oibgWRiFncO1Eh3BUCGzoUKfZuIfwuNYBV1BAAJJwMGAc17oUWqYMpi9ftHWp11jyrXMOcxZcNVSsts8ojI+y9DuYu79QRVmQalKfAQkTR6L5I9imeXdn//Z', 
    },
   ]
]  const categories = [
    'All Food',
    'Fast Food',
    'Veg',
    'Non Veg',
    'Break Fast',
    'Lunch',
    'Dinner',
    'Tea',
    'Coffee',  ];
  ];
  const [selectedCategory, setSelectedCategory] = React.useState('All Food');
  const filteredMenuItems = selectedCategory === 'All Food'
    ? menuItems
    : menuItems.filter((item) => item.category === selectedCategory);
  return (
    <div><h1 style={{ textAlign: 'center' }}>FOOD ITEMS</h1> <h1 style={{ textAlign: 'center' }}>CHOOSE </h1><div style={{ textAlign: 'center'}}> {categories.map((category) => (    <button
            onClick={() => setSelectedCategory(category)}
            style={{
              backgroundColor: selectedCategory === category ? 'lightblue' : 'orange',
              padding: '8px 16px',
              margin: '4px',
              border: '1px solid black',
              cursor: 'pointer',
            }} > {category}</button>   ))}</div>
      <div style={{ display: 'flex', flexWrap: 'wrap' }}>  {filteredMenuItems.map((item) => (   <div key={item.name} style={{border: '1px solid gray',
              margin: '10px',
              padding: '10px',
              width: '200px',
              height:'250px',
              textAlign: 'center', }}>
            <h3><img
              src={item.image}
              alt={item.name}
              style={{ width: '180px', height: '100px', }}
            />
            {item.name}</h3>
            <h5><p>{item.category}</p></h5>
            <h6><p>Price : Rs.{item.price}
              <button
              style={{
                backgroundColor: 'lightgreen',
                padding: '1px 10px',
                border: 'none',
              }}
            >
              Order Now
              >
              Order Now
            </button>
            </p>
            </h6>
          </div>
        ))}
      </div>
    </div>
  );
}

export default Food;


  


