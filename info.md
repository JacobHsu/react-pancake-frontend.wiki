next/router

src\components\Menu\index.tsx

```js
import { useRouter } from 'next/router'
import { useMenuItems } from './hooks/useMenuItems'

 const menuItems = useMenuItems()
 const activeMenuItem = getActiveMenuItem({ menuConfig: menuItems, pathname })
```

components\Menu\hooks\useMenuItems.ts

```js
import config, { ConfigMenuItemsType } from '../config/config'
  const menuItems = useMemo(() => {
    return config(t, languageCode)
  }, [t, languageCode])
return menuItems.map((item) => {
```

src\components\Menu\config\config.ts

```js
  {
    href: '/info',
    items: [
      {
        label: t('Info'),
        href: '/info',
      },
```

views\Info\components\InfoNav\index.tsx

```js
const InfoNav = () => {
const isPools = router.asPath === '/info/pools'
 <ButtonMenuItem as={NextLinkFromReactRouter} to="/info">
    {t('Overview')}
 </ButtonMenuItem>
 <ButtonMenuItem as={NextLinkFromReactRouter} to="/info/pools">
    {t('Pools')}
 </ButtonMenuItem>
```

next.config.js

```js
async rewrites() {
  return [
      {
        source: '/info/pool/:address',
        destination: '/info/pools/:address',
      },
```

src\pages\info\index.tsx

```js
import Overview from 'views/Info/Overview'

const InfoPage = () => {
  return <Overview />
}
```

src\pages\info\pools\index.tsx

```js
import Pools from 'views/Info/Pools'
const InfoPoolsPage = () => {
  return <Pools />
}
```