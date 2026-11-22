# FIGURE 3.14 (continued)

```
int
main(void)
{
    /* Draw a circle.     */
    draw_circle();

    /* Draw a triangle.   */
    draw_triangle();

    /* Draw intersecting lines.   */
    draw_intersect();

    return (0);
}

/*
 * Draws a circle
 */
void
draw_circle(void)
{
    printf("*   *   *\n");
    printf("*   *   *\n");
    printf("*   *   *\n");
}

/*
 * Draws intersecting lines
 */
void
draw_intersect(void)
{
    printf("*   \\   *\n"); /* Use 2 \'s to print 1 */
    printf("*   \\   *\n");
    printf("*/   \\   *\n");
}
```