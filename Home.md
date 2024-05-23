André Araujo Cizotti || RA: 10409439

Samuel Lopes || RA: 10403767


# Enunciado: 

![image](https://github.com/andreczz/proj-2-SO/assets/145213573/6318e2e1-9256-41cf-9661-69412159393a)

## Código:

    #include<stdlib.h>
    #include<stdio.h>

    int main(){
    int n, c, m, s, t, ca, v;
    char a, d;
    a = '4';
    m = 1;
    s = 0;
    t = 0;
    v = 0;

    printf("Digite os valores da entrada: ");
    scanf("%d", &n);
    for(int i = 0; i < n; i++) {
        scanf("%d %c", &c, &d);
        if(d != a){
            if(v > 0){
                if((c - ca) > 10){
                    s += c - ca - 10;
                }
                m++;
                v--;    
            }
            if(i == 0) t = c;
            else v++;
            ca = t;
            a = d;
        }
        t = c;
    }

    int r = c + (10 * m) - s;
    printf("%d\n", r); 

    return 0;
    }
