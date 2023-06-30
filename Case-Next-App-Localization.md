I got the big picture on what is Localization is but does not have any idea on how to integrate it to my app. Here is the answer I got from Chat GPT:

## Integrate Localization to Existing Code

To integrate localization into your Next.js app in the `pages/_app.js` file, you can follow these steps:

1. Import the necessary components and functions for localization:
```jsx
import { ThemeProvider } from '@mui/material/styles';
import { CacheProvider } from '@emotion/react';
import { createTheme } from '@mui/material/styles';
import createEmotionCache from '../src/createEmotionCache';
import { LocalizationProvider } from '@mui/lab';
import AdapterDateFns from '@mui/lab/AdapterDateFns';
import { useRouter } from 'next/router';
import * as locales from '@mui/material/locale';
```

2. Define the available locales and set the default locale:
```jsx
const availableLocales = ['enUS', 'frFR', 'deDE'];
const defaultLocale = 'enUS';
```

3. Create an Emotion cache for server-side rendering:
```jsx
const clientSideEmotionCache = createEmotionCache();
```

4. Create a custom `ThemeProvider` to apply the selected locale:
```jsx
const CustomThemeProvider = ({ children, locale }) => {
  const router = useRouter();
  const theme = createTheme();

  React.useEffect(() => {
    const handleRouteChange = (url) => {
      // Extract the locale from the URL
      const localeFromUrl = url.split('/')[1];

      // Update the selected locale
      setLocale(localeFromUrl);
    };

    // Listen to route changes
    router.events.on('routeChangeComplete', handleRouteChange);

    // Clean up the event listener on unmount
    return () => {
      router.events.off('routeChangeComplete', handleRouteChange);
    };
  }, []);

  const themeWithLocale = React.useMemo(
    () => createTheme(theme, locales[locale]),
    [locale, theme],
  );

  return (
    <ThemeProvider theme={themeWithLocale}>
      {children}
    </ThemeProvider>
  );
};
```

5. In the `MyApp` component, replace the `ThemeProvider` component with the `CustomThemeProvider`:
```jsx
export default function MyApp(props) {
  const { Component, emotionCache = clientSideEmotionCache, pageProps } = props;
  const [locale, setLocale] = React.useState(defaultLocale);

  return (
    <CacheProvider value={emotionCache}>
      <Head>
        <meta name="viewport" content="initial-scale=1, width=device-width" />
      </Head>
      <LocalizationProvider dateAdapter={AdapterDateFns}>
        <CustomThemeProvider locale={locale}>
          <Component {...pageProps} />
        </CustomThemeProvider>
      </LocalizationProvider>
    </CacheProvider>
  );
}
```

6. Update the `MyApp` component's `propTypes` to reflect the changes:
```jsx
MyApp.propTypes = {
  Component: PropTypes.elementType.isRequired,
  emotionCache: PropTypes.object,
  pageProps: PropTypes.object.isRequired,
};
```

By implementing the above changes, you can integrate localization into your Next.js app. The `CustomThemeProvider` component listens to route changes and updates the selected locale accordingly. The `ThemeProvider` applies the theme with the selected locale to the app components.