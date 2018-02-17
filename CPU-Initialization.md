All files relevant to CPU Initialization should be fully contained in `kernel/arch/{ARCH}/cpu/`

# x86
`cpu_init` is defined in `cpu/init.c` it sets up everything required for kernel to work on x86, here is how it looks like

```C
void cpu_init(void)
{
    early_console_init();
    gdt_setup(); /* defined in cpu/gdt.c */
    idt_setup(); /* defined in cpu/idt.c */
    isr_setup(); /* defined in cpu/isr.c */
    pic_setup(); /* defined in cpu/pic.c */

    /* Process boot info into generic boot structure */
    pmm_setup(boot); /* Physical Memory Manager Setup */
    vmm_setup(); /* Virtual Memory Manager Setup */

    kmain(boot); /* Start kernel main function */
}
``` 